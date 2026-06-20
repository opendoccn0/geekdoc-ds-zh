![](assets/cover.png)

![cover](assets/cover.png)

# Data Visualization with Python and JavaScript

by Kyran Dale

Copyright © 2023 Kyran Dale Limited. All rights reserved.

Published by O’Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472.

O’Reilly books may be purchased for educational, business, or sales promotional use. Online editions are also available for most titles ([http://oreilly.com](http://oreilly.com/)). For more information, contact our corporate/institutional sales department: 800-998-9938 or *corporate@oreilly.com*.

*   Acquisitions Editor: Michelle Smith
*   Development Editor: Shira Evans
*   Production Editor: Greg Hyman
*   Interior Designer: David Futato
*   Cover Designer: Karen Montgomery
*   Illustrator: Kate Dullea

*   July 2016: First Edition
*   December 2022: Second Edition

# Revision History for the Early Release

*   2021-09-29: First Release
*   2021-12-02: Second Release
*   2022-01-26: Third Release
*   2022-02-25: Fourth Release
*   2022-03-25: Fifth Release
*   2022-05-06: Sixth Release
*   2022-07-07: Seventh Release
*   2022-09-02: Eighth Release

See [http://oreilly.com/catalog/errata.csp?isbn=9781098111878](http://oreilly.com/catalog/errata.csp?isbn=9781098111878) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *Data Visualization with Python and JavaScript*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

While the publisher and the author have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the author disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-11180-9

# Chapter 1\. A Language-Learning Bridge Between Python and JavaScript

Probably the most ambitious aspect of this book is that it deals with two programming languages. Moreover, it only requires that you are competent in one of these languages. This is only possible because Python and JavaScript (JS) are fairly simple languages with much in common. The aim of this chapter is to draw out those commonalities and use them to make a learning bridge between the two languages such that core skills acquired in one can easily be applied to the other.

After showing the key similarities and differences between the two languages, I’ll show how to set up a learning environment for Python and JS. The bulk of the chapter will then deal with core syntactical and conceptual differences, followed by a selection of patterns and idioms that I use often while doing data visualization work.

# Similarities and Differences

Syntax differences aside, Python and JavaScript actually have a lot in common. After a short while, switching between them can be almost seamless.^([1](#ch01.xhtml_idm45252337427584)) Let’s compare the two from a data visualizer’s perspective:

These are the chief similarities:

*   They both work without needing a compilation step (i.e., they are interpreted).

*   You can use both with an interactive interpreter, which means you can type in lines of code and see the results right away.

*   Both have garbage collection.

*   Neither language has header files, package boilerplate, and so on.

*   Both are primarily developed with a text editor—not an IDE.

*   In both, functions are first-class citizens, which can be passed as arguments.

These are the key differences:

*   Possibly the biggest difference is that JavaScript is [single-threaded and non-blocking](http://bit.ly/1tADn8E), using asynchronous I/O. This means that simple things like file access involve the use of a callback function.

*   JS is used essentially in web development and until relatively recently was browser-bound,^([2](#ch01.xhtml_idm45252338223232)) but Python is used almost everywhere.

*   JS is the only first-class language in web browsers, Python being excluded.

*   Python has a comprehensive standard library, whereas JS has a limited set of utility objects (e.g., JSON, Math).

*   Python has fairly classical object-oriented classes, whereas JS uses prototypes.

*   JS lacks heavyweight general-purpose data-processing libs.^([3](#ch01.xhtml_idm45252338730944))

The differences here emphasize the need for this book to be bi-lingual. JavaScript’s monopoly of browser dataviz needs the complement of a conventional data-processing stack. And Python has the best there is.

# Interacting with the Code

One of the great advantages of Python and JavaScript is that because they are interpreted on the fly, you can interact with them. Python’s interpreter can be run from the command line, whereas JavaScript’s is generally accessed from the web browser through a console, usually available from the built-in development tools. In this section, we’ll see how to fire up a session with the interpreter and start trying out your code.

## Python

By far, the best command-line Python interpreter is [IPython](http://ipython.org/), which comes in three shades: the basic terminal version, an enhanced graphical version, and a browser-based notebook. Since version 4.0 the latter two have been spun out into project [Jupyter](https://jupyter.org/). The Jupyter notebook is a rather brilliant and fairly recent innovation, providing a browser-based interactive computational environment. There are pros and cons to the different versions. The command line is fastest to scratch a problematic itch but lacks some bells and whistles, particularly embedded plotting courtesy of [*Matplotlib*](http://matplotlib.org/) and friends. The makes it suboptimal for [*Pandas*-based data-processing](http://pandas.pydata.org/) and data visualization work. Of the other two, both are better for multiline coding (e.g., trying out functions) than the basic interpreter, but I find the graphical Qt console more intuitive, having a familiar command line rather than executable cells.^([4](#ch01.xhtml_idm45252336580240)) The great boon of the Notebook is session persistence and the possibility of web access.^([5](#ch01.xhtml_idm45252338004480)) The ease with which one can share programming sessions, complete with embedded data visualizations, makes the notebook a fantastic teaching tool as well as a great way to recover programming context. That’s why the Python chapters of this book have accompanying Jupyter notebooks.

You can start an ipython session at the command-line like this:

```
$ ipython
```

To start a Jupyter notebook just run `jupyter` at the command-line.

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

Then open a browser tab at the URL specified (+http://localhost:8888 in the case) and start reading or writing Python notebooks.

## JavaScript

There are lots of options for trying out JavaScript code without starting a server, though the latter isn’t that difficult. Because the JavaScript interpreter comes embedded in all modern web browsers, there are a number of sites that let you try out bits of JavaScript along with HTML and CSS and see the results. [*Codepen*](https://codepen.io/accounts/signup/user/free) is a good option. These sites are great for sharing code and trying out snippets, and usually allow you to add libraries such as *D3.js* with a few mouse-clicks.

If you want to try out code one-liners or quiz the state of live code, browser-based consoles are your best bet. With Chrome, you can access the console with the key combo Ctrl-Shift-J. As well as trying little JS snippets, the console allows you to drill down into any objects in scope, revealing their methods and properties. This is a great way to quiz the state of a live object and search for bugs.

One disadvantage of using online JavaScript editors is losing the power of your favorite editing environment, with linting, familiar keyboard shortcuts, and the like (see [Chapter 3](#ch03.xhtml_chapter_webdev101)). Online editors tend to be rudimentary, to say the least. If you anticipate an extensive JavaScript session and want to use your favorite editor, the best bet is to run a local server.

First, create a project directory—called *sandpit*, for example—and add a minimal HTML file that includes a JS script:

```
sandpit
├── index.xhtml
└── script.js
```

The *index.xhtml* file need only be a few lines long, with an optional `div` placeholder on which to start building your visualization or just trying out a little DOM manipulation.

```
<!-- index.xhtml -->
<!DOCTYPE html>
<meta charset="utf-8">

<div id='viz'></div>

<script type="text/javascript" src="script.js" async></script>
```

You can then add a little JavaScript to your *script.js* file:

```
// script.js
var data = [3, 7, 2, 9, 1, 11];
var sum = 0;
data.forEach(function(d){
    sum += d;
});

console.log('Sum = ' + sum);
// outputs 'Sum = 33'
```

Start your development server in the project directory using Python’s `http` module:

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

Then open your browser at *[*http://localhost:8000*](http://localhost:8000)*, press Ctrl-Shift-J (Cmd-Opt-J on OS X) to access the console and you should see [Figure 1-1](#ch01.xhtml_langbridge_sum33), showing the logged output of the script (see [Chapter 3](#ch03.xhtml_chapter_webdev101) for further details).

![dvpj 0201](assets/dvpj_0201.png)

###### Figure 1-1\. Outputting to the Chrome console

Now that we’ve established how to run the demo code, let’s start building a bridge between Python and JavaScript. First, we’ll cover the basic differences in syntax. As you’ll see, they’re fairly minor and easily absorbed.

# Basic Bridge Work

In this section, I’ll contrast the basic nuts and bolts of programming in the two languages.

## Style Guidelines, PEP 8, and use strict

Where JavaScript style guidelines are a bit of a free-for-all (with people often defaulting to those used by a big library like React), Python has a Python Enhancement Proposal (PEP) dedicated to it. I’d recommend getting acquainted with PEP-8 but not submitting totally to its leadership. It’s right about most things, but there’s room for some personal choice here. There’s a handy online checker [here](http://pep8online.com/), which will pick up any infractions of PEP-8.

In Python, you should use four spaces to indent a code block. JavaScript is less strict, but two spaces is the most common indent.

One recent addition to JavaScript (Ecmascript 5) is the `'use strict'` directive, which imposes strict mode. This mode enforces some good JavaScript practice, which includes catching accidental global declarations, and I thoroughly recommend its use. To use it, just place the string at the top of your function or module:

```
(function(foo){
  'use strict';
  // ...
}(window.foo = window.foo || {});
```

## CamelCase Versus Underscore

JS conventionally uses CamelCase (e.g., `processStudentData`) for its variables, whereas Python, in accordance with PEP-8, uses underscores (e.g., `process_student_data`) in its variable names (see Section B in Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js)). By convention (and convention is more important in the Python ecosystem than JS), Python uses capitalized CamelCase for class declarations (see the following example), uppercase for constants, and underscores for everything else:

```
FOO_CONST = 10
class FooBar(object): # ...
def foo_bar():
    baz_bar = 'some string'
```

## Importing Modules, Including Scripts

Using other libraries in your code, either your own or third-party, is fundamental to modern programming, which makes it all the more surprising that until relatively recently JavaScript didn’t have a dedicated way of doing it.^([6](#ch01.xhtml_idm45252325914288)) Python has a simple import system that, on the whole, works pretty well.

The good news on the JavaScript front is that since Ecmascript 6, JavaScript has addressed this issue, with the addition of `import` and `export` statements for encapsulated modules. Ecmascript 6 will be getting browser support soon but as of late 2021, for cross-browser support you need a converter to Ecmascript 5, such as [Babel.js](https://babeljs.io/). Meanwhile, although there have been many attempts to create a reasonable client-side modular system, none have really achieved critical mass and all are a little awkward to use. For now, I recommend using the well-established HTML `<script>` tag to include scripts. So to include the D3 visualization library, you would add this tag to your main HTML file, conventionally *index.xhtml*:

```
<!DOCTYPE html>
<meta charset="utf-8">
...
  <script src="http://d3js.org/d3.v7.min.js"></script>
```

You can include the script anywhere in your HTML file, but it’s best practice to add scripts after the body (div tags, etc.) section.^([7](#ch01.xhtml_idm45252325841728)) Note that the order of the `<script>` tags is important. If a script is dependent on a module (e.g., it uses the D3 library), its `<script>` tag must be placed after that of the module. In other words, big library scripts, such as jQuery and D3, will be included first.

Python comes with “batteries included,” a comprehensive set of libraries covering everything from extended data containers (`collections`) to working with the family of CSV files (`csv`). If you want to use one of these, just import it using the `import` keyword:

```
In [1]: import sys

In [2]: sys.platform
Out[2]: 'linux'
```

If you don’t want to import the whole library or want to use an alias, you can use the `as` and `from` keywords instead:

```
import pandas as pd
from csv import DictWriter, DictReader
from numpy import * 

df = pd.read_json('data.json')
reader = DictReader('data.csv')
md = median([12, 56, 44, 33])
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO1-1)

This imports all the variables from the module into the current namespace and is almost always a bad idea. One of the variables could mask an existing one, and it goes against the Python best practice of explicit being better than implicit. One exception to this rule is if you are using the Python interpreter interactively. In this limited context, it may make sense to import all functions from a library to cut down on key presses; for example, importing all the math functions (`from math import *`) if doing some Python math hacking.

If you import a nonstandard library, Python uses `sys.path` to try to find it. `sys.path` consists of:

*   The directory containing the importing module (current directory)

*   The `PYTHOPATH` variable, containing a list of directories

*   The installation-dependent default, where libraries installed using `pip` or `easy_install` will usually be placed

Big libraries are often packaged, divided into submodules. These submodules are accessed by dot notation:

```
import matplotlib.pyplot as plt
```

Packages are constructed from the filesystem via *__init__.py* files, usually empty, as shown in [Example 1-1](#ch01.xhtml_pyjs_import). The presence of an init file makes the directory visible to Python’s import system.

##### Example 1-1\. Building a Python package

```
mypackage
├── __init__.py
...
├── core
│   └── __init__.py
│   ...
...
└── io
    ├── __init__.py
    └── api.py
    ...
    └── tests
        └── __init__.py
        └── test_data.py
        └── test_excel.py 
        ...
...
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO2-1)

You would import this module using `from mypackage.io.tests import test_excel`.

You can access packages on `sys.path` from the root directory (that’s `mypackage` in [Example 1-1](#ch01.xhtml_pyjs_import)) using dot notation. A special case of `import` is intrapackage references. The *test_excel.py* submodule in [Example 1-1](#ch01.xhtml_pyjs_import) can import submodules from the `mypackage` package both absolutely and relatively:

```
from mypackage.io.tests import test_data 
from . import test_data 
import test_data 
from ..io import api 
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-1)

Imports the *test_data.py* module absolutely, from the package’s head directory.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-2)

An explicit (`. import`) and implicit relative import.

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-4)

A relative import from a sibling package of *tests*.

## Keeping Your Namespaces Clean

The variables defined in Python modules are encapsulated, which means that unless you import them explicitly (e.g., `from foo import baa`), you will be accessing them from the imported module’s namespace using dot notation (e.g., `foo.baa`). This modularization of the global namespace is quite rightly seen as a very good thing and plays to one of Python’s key tenets: the importance of explicit statements over implicit. When analyzing someone’s Python code you should be able to see exactly where a class, function, or variable has come from. Just as importantly, preserving the namespace limits the chance of conflicting or masking variables —a big potential problem as code bases get larger.

One of the main criticisms of JavaScript, and a fair one, is that it plays fast and loose with namespace conventions. The most egregious example of this is that variables declared outside of functions or missing the `var` keyword^([8](#ch01.xhtml_idm45252325506560)) are global rather than confined to the script in which they are declared. If you can deal with the overhead of setting up a modern, modular JavaScript you get Python like encapsulation with imported and exported variables. While keeping things simple and using JavaScript scripts, there are various ways to rectify this situation, but the one I use and recommend is to make each of your scripts a self-calling function. This makes all variables declared via `var` local to the script/function, preventing them from polluting the global namespace. A new JavaScript [`let`](https://stackoverflow.com/questions/762011/whats-the-difference-between-using-let-and-var) keyword, which is block-scoped, is pretty much always preferable to `var`. Any objects, functions, and variables you want to make available to other scripts can be attached to an object that is part of the global namespace.

[Example 1-2](#ch01.xhtml_pyjs_module) demonstrates a module pattern. The boilerplate head and tail (labeled ![1](assets/1.png) and ![3](assets/3.png)) effectively create an encapsulated module. This pattern is far from a perfect solution to modular JavaScript but is the best compromise I know until Ecmascript 6 and a dedicated import system for the browser becomes standard. One obvious disadvantage is that the module is part of the global namespace, which means, unlike in Python, there is no need to explicitly import it.

##### Example 1-2\. A module pattern for JavaScript

```
(function(nbviz) { 
    'use strict';
    // ...
    nbviz.updateTimeChart = function(data) { 
    // ...
}(window.nbviz = window.nbviz || {})); 
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-1)

Receives the global `nbviz` object.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-2)

Attaches the `updateTimeChart` method to the global `nbviz` object, effectively *exporting* it.

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-3)

If an `nbviz` object exists in the global (window) namespace, pass it into the module function; otherwise, add it to the global namespace.

## Outputting “Hello World!”

By far the most popular initial demonstration of any programming language is getting it to print or communicate “Hello World!” in some form, so let’s start with getting output from Python and JavaScript.

Python’s output couldn’t be much simpler, but version 3 sees a change to the `print` statement, making it a proper function:^([9](#ch01.xhtml_idm45252325414160))

```
# In Python 2*
print 'Hello World!'

# In Python 3+
print('Hello World!')
```

You can use Python 3’s print function in Python 2 by importing it from the `__future__` module:

```
from __future__ import print_function
```

If you’re not using Python 3, then this is a sensible approach but I would strongly recommend moving to the newer Python.

JavaScript has no print function, but you can log output to the browser console:

```
console.log('Hello World!);
```

## Simple Data Processing

A good way to get an overview of the language differences is to see the same function written in both. Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js) show a small, contrived example of data munging in Python and JavaScript, respectively. We’ll use these to compare Python and JS syntax.

##### Example 1-3\. Simple data munging with Python

```
# A
student_data = [
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Alice', 'id':1,  'scores':[75, 90, 64, 88]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', 'id':3, 'scores':[64, 58, 53, 62]},
]

# B
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ Perform some basic stats on some student data. """

    # C
    for sdata in data:
        av = sum(sdata['scores'])/float(len(sdata['scores']))
        sdata['average'] = av

        if av > merit_threshold:
            sdata['assessment'] = 'passed with merit'
        elif av > pass_threshold:
            sdata['assessment'] = 'passed'
        else:
            sdata['assessment'] = 'failed'
        # D
        print("%s's (id: %d) final assessment is: %s"%(
          sdata['name'], sdata['id'], sdata['assessment'].upper()))

# E
if __name__ == '__main__':
    process_student_data(student_data)
```

##### Example 1-4\. Simple data munging with JavaScript

```
// A (note deliberate and valid inconsistency in keys: some quoted
// and some unquoted)
var studentData = [
    {name: 'Bob', id:0, 'scores':[68, 75, 76, 81]},
    {name: 'Alice', id:1, 'scores':[75, 90, 64, 88]},
    {'name': 'Carol', id:2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', id:3, 'scores':[64, 58, 53, 62]},
];

// B
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?\
    passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?\
    meritThreshold: 75;

    // C
    data.forEach(function(sdata){
        var av = sdata.scores.reduce(function(prev, current){
            return prev+current;
        },0) / sdata.scores.length;
        sdata.average = av;

        if(av > meritThreshold){
            sdata.assessment = 'passed with merit';
        }
        else if(av > passThreshold){
            sdata.assessment = 'passed';
        }
        else{
            sdata.assessment = 'failed';
        }
        // D
        console.log(sdata.name + "'s (id: " + sdata.id +
          ") final assessment is: " +
            sdata.assessment.toUpperCase());
    });

}

// E
processStudentData(studentData);
```

## String Construction

Section D in Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js) show the standard way to print output to the console or terminal. JavaScript has no `print` statement but will log to the browser’s console through the `console` object.

```
console.log(sdata.name + "'s (id: " + sdata.id +
  ") final assessment is: " + sdata.assessment.toUpperCase());
```

Note that the integer variable `id` is coerced to a string, allowing concatenation. Python doesn’t perform this implicit coercion, so attempting to add a string to an integer in this way gives an error. Instead, explicit conversion to string form is achieved through one of the `str` or `repr` functions.

In section A of [Example 1-3](#ch01.xhtml_ex1_py), the output string is constructed with C type formatting. String (`%s`) and integer (`%d`) placeholders are provided by a final tuple (`%(…)`):

```
print("%s's (id: %d) final assessment is: %s"
  %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

These days, I rarely use Python’s `print` statement, opting for the much more powerful and flexible `logging` module, which is demonstrated in the following code block. It takes a little more effort to use, but it is worth it. Logging gives you the flexibility to direct output to a file and/or the screen, adjusting the logging level to prioritize certain information, and a whole load of other useful things. Check out the details [here](https://docs.python.org/3/howto/logging.xhtml).

```
import logging
logger = logging.getLogger(__name__) 
//...
logger.debug('Some useful debugging output')
logger.info('Some general information')

// IN INITIAL MODULE
logging.basicConfig(level=logging.DEBUG) 
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-1)

Creates a logger with the name of this module.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-2)

You can set the logging level, an output file as opposed to the default to screen.

## Significant Whitespace Versus Curly Brackets

The syntactic feature most associated with Python is significant whitespace. Whereas languages like C and JavaScript use whitespace for readability and could easily be condensed into one line,^([10](#ch01.xhtml_idm45252324549232)) in Python leading spaces are used to indicate code blocks and removing them changes the meaning of the code. The extra effort required to maintain correct code alignment is more than compensated for by increased readability—you spend far longer reading than writing code and the easy reading of Python is probably the main reason why the Python library ecosystem is so healthy. Four spaces is pretty much mandatory (see PEP 8) and my personal preference is for what is known as *soft tabs*, where your editor inserts (and deletes) multiple spaces instead of a tab character.^([11](#ch01.xhtml_idm45252324506160))

In the following code, the indentation of the `return` statement must be four spaces by convention:^([12](#ch01.xhtml_idm45252324504400))

```
def doubler(x):
    return x * 2
#  |<-this spacing is important
```

JavaScript doesn’t care about the number of spaces between statements and variables, using curly brackets to demark code blocks, the two doubler functions in this code being equivalent:

```
let doubler = function(x){
  return x * 2;
}

let doubler=function(x){return x*2;}
```

Much is made of Python’s whitespace, but most good coders I know set up their editors to enforce indented code blocks and a consistent look and feel. Python merely enforces this good practice. And, to reiterate, I believe the extreme readability of Python code contributes as much to Python’s supremely healthy ecosystem as its simple syntax.

## Comments and doc-strings

To add comments to code, Python uses hashes, *#*:

```
# ex.py, a single informative comment

data = {} # Our main data-ball
```

By contrast, JavaScript uses the C language convention of double backslashes (*//*) or */* … */* for multiline comments:

```
// script.js, a single informative comment
/* A multiline comment block for
function descriptions, library script
headers, and the like */
let data = {}; // Our main data-ball
```

In addition to comments, and in keeping with its philosophy of readability and transparency, Python has documentation strings (docstrings) by convention. The `process_student_data` function in [Example 1-3](#ch01.xhtml_ex1_py) has a triple-quoted line of text at its top that will automatically be assigned to the function’s `__doc__` attribute. You can also use multiline doc-strings.

```
def doubler(x):
    """This function returns double its input."""
    return 2 * x

def sanitize_string(s):
    """This function replaces any string spaces
    with '-' after stripping any whitespace
    """
    return s.strip().replace(' ', '-')
```

Doc-strings are a great habit to get into, particularly if you are working collaboratively. They are understood by most decent Python editing toolsets and are also used by such automated documentation libraries as [*Sphinx*](http://sphinx-doc.org/). The string-literal doc-string is accessible as the `doc` property of a function or class.

## Declaring Variables, let, var

JavaScript uses `let` or `var` to declare variables. Generally speaking, `let` is almost always the right choice.

Strictly speaking, JS statements should be terminated with a semicolon as opposed to Python’s newline. You will see examples where the semicolon is dispensed with, and modern browsers will usually do the right thing here. There are few edge-cases that could necessitate the use of a semi-colon (e.g., it can trip up code minifiers and compressors that remove whitespace) but generally I find that the loss of clutter and improvement in readablity are a worthwhile compromise to coding without the semi-colons.

###### Tip

JavaScript has *variable hoisting*, which means variables declared with `var` are processed before any other code. This means declaring them anywhere in the function is equivalent to declaring them at the top. This can result in weird errors and confusion. Explicitly placing `var`s at the top avoids this but it’s better to use the modern `let` and have scoped declarations.

## Strings and Numbers

The *name* strings used in the student data (see Section A of Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js)) will be interpreted as UCS-2 (the parent of unicode UTF-16) in JavaScript,^([13](#ch01.xhtml_idm45252324280416)) and Unicode (UTF-8 by default) in Python 3.^([14](#ch01.xhtml_idm45252324278816))

Both languages allow single and double quotes for strings. If you want to include a single or double quote in the string, then enclose with the alternative, like so:

```
pub_name = "The Brewer's Tap"
```

The `scores` in Section A of [Example 1-4](#ch01.xhtml_ex1_js) are stored as JavaScript’s one numeric type, double-precision 64-bit (IEEE 754) floating-point numbers. Although JavaScript has a `parseInt` conversion function, when used with floats,^([15](#ch01.xhtml_idm45252324262704)) it is really just a rounding operator, similar to `floor`. The type of the parsed `number` is still `number`:

```
var x = parseInt(3.45); // 'cast' x to 3
typeof(x); // "number"
```

Python has three numeric types: the 32-bit `int`,to which the student scores are cast, a `float` equivalent (IEE 754) to JS’s `number`, and a `long` for arbitrary precision integer arithmetic. This means that Python can represent any integer, whereas JavaScript is more limited.^([16](#ch01.xhtml_idm45252324222352)) Python’s casting changes type:

```
foo = 3.4 # type(foo) -> float
bar = int(3.4) # type(bar) -> int
```

The nice thing about Python and JavaScript numbers is that they are easy to work with and usually do what you want. If you need something more efficient, Python has the *NumPy* library, which allows fine-grained control of your numeric types (you’ll learn more about NumPy in [Chapter 6](#ch06.xhtml_chapter_numpy)). In JavaScript, aside from some cutting-edge projects, you’re pretty much stuck with 64-bit floats.

## Booleans

Python differs from the JavaScript and the C class languages in using named boolean operators. Other than that, they work pretty much as expected. This table gives a comparison:

| **Python** | `bool` | `True` | `False` | `not` | `and` | `or` |
| **JavaScript** | `boolean` | `true` | `false` | `!` | `&&` | +` |

Python’s capitalized `True` and `False` is an obvious trip-up for any JavaScripter and vice versa, but any decent syntax highlighting should catch that, as should your code linter.

Rather than always returning boolean true or false, both Python and JavaScript `and`/`or` expressions return the result of one of the arguments, which may of course be a boolean value. [Table 1-1](#ch01.xhtml_table0201) shows how this works, using Python to demonstrate.

Table 1-1\. Python’s boolean operators

| Operation | Result |
| --- | --- |
| x or y | if x is false, then y, else x |
| x and y | if x is false, then x, else y |
| not x | if x is false, then `True`, else `False` |

This fact allows for some occasionally useful variable assignments:

```
rocket_launch = True
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'All OK'

rocket_launch = False
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'We have a problem!'
```

## Data Containers: Dicts, Objects, Lists, Arrays

Roughly speaking, JavaScript `objects` can be used like Python `dict`s, and Python `list`s like JavaScript arrays. Python also has a tuple container, which functions like an immutable list. Here are some examples:

```
# Python
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
t = ('an', 'immutable', 'container')
```

```
// JavaScript
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
```

As shown in Section A of Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js), while Python’s `dict` keys must be quote-marked strings (or hashable types), JavaScript allows you to omit the quotes if the property is a valid identifier (i.e., not containing special characters such as spaces and dashes). So in our `studentData` objects, JS implicitly converts the property `'name'` to string form.

The student data declarations look pretty much the same and, in practice, are used pretty much the same, too. The key difference to note is that while the curly-bracketed containers in the JS `studentData` look like Python `dict`s, they are actually a shorthand declaration of JS [objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects), a somewhat different data container.

In JS data visualization, we tend to use arrays of objects as the chief data container and here, JS objects function much as a Pythonista would expect. In fact, as demonstrated in the following code, we get the advantage of both dot notation and key-string access, the former being preferred where applicable (keys with spaces or dashes needing quoted strings):

```
var foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5, same as Python
```

It’s good to be aware that although they can be used like Python dictionaries, JavaScript objects are much more than just containers (aside from primitives like strings and numbers, pretty much everything in JavaScript is an object).^([17](#ch01.xhtml_idm45252323933024)) But in most dataviz examples you see, they are used very much like Python `dict`s.

[Table 1-2](#ch01.xhtml_table0202) converts basic list operations.

Table 1-2\. Lists and arrays

| JavaScript array (a) | Python list (l) |
| --- | --- |
| `a.length` | `len(l)` |
| `a.push(item)` | `l.append(item)` |
| `a.pop()` | `l.pop()` |
| `a.shift()` | `l.pop(0)` |
| `a.unshift(item)` | `l.insert(0, item)` |
| `a.slice(start, end)` | `l[start:end]` |
| `a.splice(start, howMany, i1, …)` | `l[start:end] = [i1, …]` |

## Functions

Section B of Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js) shows a function declaration. Python uses `def` to indicate a function:

```
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ Perform some basic stats on some student data. """
    ...
```

whereas JavaScript uses `function`:

```
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?
      meritThreshold: 75;
    ...
}
```

Both have a list of parameters. With JS, the function code block is indicated by the curly brackets *{ … }*; with Python, the code block is defined by a colon and indentation.

JS has an alternative way of defining a function called the *function expression*, which you may see in examples:

```
let processStudentData = function( ...){
```

There is now a shortened form , which is becoming more popular:

```
let processStudentData = ( ...) => {
```

The differences are subtle enough not to worry about for now.^([18](#ch01.xhtml_idm45252323759936))

Function parameters is an area where Python’s handling is a great deal more sophisticated than JavaScript’s. As you can see in `process_student_data` (Section B in [Example 1-3](#ch01.xhtml_ex1_py)), Python allows default arguments for the parameters. In JavaScript, all parameters not used in the function call are declared as *undefined*.

Until recently, in order to set a default value for these, we had to perform a distinctly hacky conditional (ternary) expression. You may see this in older libraries or code-examples:

```
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?
      passThreshold: 60;
    ...
```

The good news for JavaScripters is that recent versions of JavaScript, based on Ecmascript 6, allows Python-like [default parameters](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Functions/default_parameters):

```
function processStudentData(data, passThreshold=60,
  meritThreshold=75){
...
```

## Iterating: for Loops and Functional Alternatives

Section C in Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js) shows our first major departure, demonstrating JavaScript’s functional chops.

Python’s `for` loops are simple, intuitive, and effective on any iterator, such as arrays and `dict`s. One gotcha with `dict`s is that standard iteration is by key, not items. For example:

```
foo = {'a':3, 'b':2}
for x in foo:
    print(x)
# outputs 'a' 'b'
```

To iterate over the key-value pairs, use the `dict`’s `items` method like so:

```
for x in foo.items():
    print(x)
# outputs key-value tuples ('a', 3) ('b' 2)
```

You can assign the key/values in the `for` statement for convenience. For example:

```
for key, value in foo.items():
```

Because Python’s `for` loop works on anything with the correct iterator plumbing, you can do cool things like loop over file lines:

```
for line in open('data.txt'):
    print(line)
```

Coming from Python, JS’s for loop is a pretty horrible, unintuitive thing. Here’s an example:

```
for(var i in ['a', 'b', 'c']){
  console.log(i)
}
# outputs 1, 2, 3
```

JS’s `for .. in` returns the index of the array’s items, not the items themselves. To compound matters, for the Pythonista, the order of iteration is not guaranteed, so the indices could be returned in non-consecutive order.

Shifting between Python and JS `for` loops is hardly seamless, demanding you keep on the ball. The good news is that you hardly need to use JS `for` loops these days. In fact, I almost never find the need. That’s because JS has recently acquired some very powerful first-class functional abilities, which have more expressive power and less scope for confusion with Python and, once you get used to them, quickly become indispensable.^([19](#ch01.xhtml_idm45252323433776))

Section C in [Example 1-4](#ch01.xhtml_ex1_js) demonstrates `forEach()`, one of the *functional* methods available to modern JavaScript arrays.^([20](#ch01.xhtml_idm45252323430880)) `forEach()` iterates over the array’s items, sending them in turn to an anonymous callback function defined in the first argument, where they can be processed. The true expressive power of these functional methods comes from chaining them (maps, filters, etc.), but already we have a cleaner, more elegant iteration with none of the awkward bookkeeping of old.

The callback function receives index and the original array as an optional second argument.

```
data.forEach(function(currentValue, index){//---
```

Until recently even iterating over an object’s key-value pairs was fairly tricky. Unlike Python’s `dict`s, objects could have inherited properties from the prototyping chain, so you had to use a `hasOwnProperty` guard to filter these out. You may well come across code like this:

```
var obj = {a:3, b:2, c:4};
for (var prop in obj) {
  if( obj.hasOwnProperty( prop ) ) {
    console.log("o." + prop + " = " + obj[prop]);
  }
}
// out: o.a = 3, o.b = 2, o.c = 4
```

Whereas JS arrays have a set of native functional iterator methods (`map`, `reduce`, `filter`, `every`, `sum`, `reduceRight`), `Object`s—in their guise as pseudo-dictionaries—don’t. The good news is that the `Object` class has recently acquired some useful additional methods which fill this gap. So you can iterate through the key-value pairs using the `entries` method:

```
var obj = {a:3, b:2, c:4};
for (const [key, value] of Object.entries(object1)) {
  console.log(`${key}: ${value}`); 
}
// out: a: 3
        b: 2 ...
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO6-1)

note the string template form `${foo}` for printing variables.

## Conditionals: if, else, elif, switch

Section C in Examples [1-3](#ch01.xhtml_ex1_py) and [1-4](#ch01.xhtml_ex1_js) shows Python and JavaScript conditionals in action. Aside from JavaScript’s bracket fetish, the statements are very similar; the only real difference being Python’s extra `elif` keyword, a convenient conjunction of `else if`.

Though much requested, Python does not have the `switch` statement found in most high-level languages. JS does, allowing you to do this:

```
switch(expression){
  case value1:
    // execute if expression === value1
    break; // optional end expression
  case value2:
    //...
  default:
    // if other matches fail
```

## File Input and Output

Browser-based JavaScript has no real equivalent of file input and output (I/O), but Python’s is as simple as could be:

```
# READING A FILE
f = open("data.txt") # open file for reading

for line in f: # iterate over file lines
    print(line)

lines = f.readlines() # grab all lines in file into array
data = f.read() # read all of file as single string

# WRITING TO A FILE
f = open("data.txt", 'w')
# use 'w' to write, 'a' to append to file
f.write("this will be written as a line to the file")
f.close() # explicitly close the file
```

One much recommended best practice is to use Python’s `with`, `as` context manager when opening files. This ensures they are closed automatically when leaving the block, essentially providing syntactic sugar for a `try`, `except`, `finally` block. Here’s how to open a file using `with`, `as`:

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

JavaScript does, however, have the roughtly analagous `fetch` method for fetching a resource from the network, based on its URL. So to fetch a dataset from the web-site’s server, in the *static/data* directory you do this:

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
  console.log(response.json())
})
Out:
[{name: 'Albert Einstein', category: 'Physics'...
```

The [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) is thoroughly documented at Mozilla.

## Classes and Prototypes

Possibly the cause of more confusion that any other topic is JavaScript’s choice of prototypes rather than classical classes as its chief object-oriented programming (OOP) element. I have come to appreciate the concept of prototypes, if not its JS implementation, which could have been cleaner. Nevertheless, once you get the basic principle, you may find that it is actually a better mental model for much of what we do as programmers than classical OOP paradigms.

I remember, when I first started my forays into more advanced languages like C++, falling for the promise of OOP, particularly class-based inheritance. Polymorphism was all the rage and Shape classes were being subclassed to rectangles and ellipses, which were in turn subclassed to more specialized squares and circles.

It didn’t take long to realize that the clean class divisions found in the textbooks were rarely found in real programming and that trying to balance generic and specific APIs quickly became fraught. In this sense, I find composition and mix-ins much more useful as a programming concept than attempts at extended subclassing and often avoid all these by using functional programming techniques, particularly in JavaScript. Nevertheless, the class/prototype distinction is an obvious difference between the two languages, and the more you understand its nuances, the better you’ll code.^([21](#ch01.xhtml_idm45252322958320))

Python’s classes are fairly simple affairs and, as with most of the language, easy to use. I tend to think of them these days as a handy way to encapsulate data with a convenient API, and rarely extend sub-classing beyond one generation. Here’s a simple example:

```
class Citizen(object):

    def __init__(self, name, country): 
        self.name = name
        self.country = country

     def __str__(self): 
        return 'Citizen %s from %s'%(self.name, self.country)

     def print_details(self):
          print('Citizen %s from %s'%(self.name, self.country))

groucho = Citizen('Groucho M.', 'Freedonia') 
print(groucho) # or groucho.print_details()
Out:
Citizen Groucho M. from Freedonia
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-1)

Python classes have a number of double-underscored special methods, `__init__` being the most common, called when the class instance is created. All instance methods have a first, explicit `self` argument (you could name it something else, but it’s a very bad idea), which refers to the instance. In this case, we use it to set name and country properties.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-2)

You can override the class’s string method, which is used when the `print` function is called on an instance.

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-3)

Creates a new `Citizen` instance, initialized with name and country.

Python follows a fairly classical pattern of class inheritance. It’s easy to do, which is probably why Pythonistas make a lot of use of it. Let’s customize the `Citizen` class to create a (Nobel Prize) `Winner` class with a couple of extra properties:

```
class Winner(Citizen):

    def __init__(self, name, country, category, year):
        super(Winner, self).__init__(name, country) 
        self.category = category
        self.year = year

    def __str__(self):
        return 'Nobel winner %s from %s, category %s, year %s'\
        %(self.name, self.country, self.category,\
        str(self.year))

w = Winner('Albert E.', 'Switzerland', 'Physics', 1921)
w.print_details()
Out:
Nobel prize-winner Albert E. from Switzerland, category Physics,
year 1921
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO8-1)

We want to reuse the superclass `Citizen’s` `__init__` method, using this `Winner` instance as `self`. The `super` method scales the inheritance tree one branch from its first argument, supplying the second as instance to the class-instance method.

I think the best article I have read on the key difference between JavaScript’s prototypes and classical classes is Reginald Braithwaite’s [“OOP, JavaScript, and so-called Classes”](http://raganwald.com/2015/05/11/javascript-classes.xhtml). This quote sums up the difference between classes and prototypes as nicely as any I’ve found:

> The difference between a prototype and a class is similar to the difference between a model home and a blueprint for a home.

When you instantiate a C++ or Python class, a blueprint is followed, creating an object and calling its various constructors in the inheritance tree. In other words, you start from scratch and build a nice, pristine new class instance.

With JavaScript prototypes, you start with a model home (object) that has rooms (methods). If you want a new living room, you can just replace the old one with something in better colors. If you want a new conservatory, then just make an extension. But rather than building from scratch with a blueprint, you’re adapting and extending an existing object.

With that necessary theory out of the way and the reminder that object inheritance is useful to know but hardly ubiquitous in dataviz, let’s see a simple JavaScript prototype object in [Example 1-5](#ch01.xhtml_bridge_citizen_js).

##### Example 1-5\. A simple JavaScript object

```
var Citizen = function(name, country){ 
  this.name = name; 
  this.country = country;
};

Citizen.prototype = { 
  logDetails: function(){
    console.log(`Citizen ${this.name} from ${this.country}`);
  }
};

var c = new Citizen('Groucho M.', 'Freedonia'); 

c.logDetails();
Out:
Citizen Groucho M. from Freedonia

typeof(c) # object
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-1)

This function is essentially an initialiser, invoked by the `new` operator.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-2)

`this` is an implicit reference to the *calling context* of the function. For now, it behaves as you would expect and even though it looks a little like Python’s `self`, the two are quite different, as we’ll see.

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-3)

The methods specified here will both override any prototypical methods up the inheritance chain and be inherited by any objects derived from `Citizen`.

[![4](assets/4.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-4)

`new` is used to create a new object, set its prototype to that of the `Citizen` constructor function, and then call the `Citizen` constructor function on the new object.

JavaScript has recently acquired some [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) allowing classes to be declared. This essentially wraps the Object based form (see [Example 1-5](#ch01.xhtml_bridge_citizen_js)) in something more familiar to programmers coming from `class` based languages like `Java` and `C#`. I think it’s fair to say that classes haven’t really taken off in frontend, browser-based JavaScript, having been usurped somewhat by new frameworks with an emphasis on reusable components (e.g. React, Vue, Svelte). Here’s how we would implement the *Citizen* `Object` shown in [Example 1-5](#ch01.xhtml_bridge_citizen_js):

```
class Citizen {
  constructor(name, country) {
    this.name = name
    this.country = country
  }

  logDetails() {
    console.log(`Citizen ${this.name} from ${this.country}`)
  }
}

const c = new Citizen('Groucho M.', 'Freedonia')
```

I included [Example 1-5](#ch01.xhtml_bridge_citizen_js), which shows `new` in JavaScript object instantiation, because you will run into its use a fair deal. But the syntax is already a little awkward and gets quite a bit worse when you try to do inheritance. Ecmascript 5 introduced the `Object.create` method, a better way to create objects and to implement inheritance. I’d recommend using it in your own code, but `new` will probably crop up in some third-party libraries.

Let’s use `Object.create` to create a `Citizen` and its `Winner` inheritor. To emphasize, JavaScript has many ways to do this, but [Example 1-6](#ch01.xhtml_bridge_prototype_inheritance) shows the cleanest I have found and my personal pattern.

##### Example 1-6\. Prototypical inheritance with Object.create

```
var Citizen = { 
    setCitizen: function(name, country){
        this.name = name;
        this.country = country;
        return this;
    },
    printDetails: function(){
        console.log('Citizen ' + this.name + ' from ',\
        + this.country);
    }
};

let Winner = Object.create(Citizen);

Winner.setWinner = function(name, country, category, year){
    this.setCitizen(name, country);
    this.category = category;
    this.year = year;
    return this;
};

Winner.logDetails = function(){
    console.log('Nobel winner ' + this.name + ' from ' +
    this.country + ', category ' + this.category + ', year ' +
    this.year);
};

let albert = Object.create(Winner)
    .setWinner('Albert Einstein', 'Switzerland', 'Physics', 1921);

albert.logDetails();
Out:
Nobel winner Albert Einstein from Switzerland, category
Physics, year 1921
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO10-1)

`Citizen` is now an object rather than a constructor function. Think of this as the base house for any new buildings such as `Winner`.

To reiterate, prototypical inheritance is not seen that often in JavaScript dataviz, particularly the 800-pound gorilla D3 with its emphasis on declarative and functional patterns, with *raw* unencapsulated data being used to stamp its impression on the web page.

The tricky class/prototype comparison concludes this section on basic syntactic differences. Now let’s look at some common patterns seen in dataviz work with Python and JS.

# Differences in Practice

The syntactic differences between JS and Python are important to know and thankfully outweighed by their syntactic similarities. The meat and potatoes of imperative programming, loops, conditionals, data declaration, and manipulation is much the same. This is all the more so in the specialized domain of data processing and data visualization where the languages’ first-class functions allow common idioms.

What follows is a less-than-comprehensive list of some important patterns and idioms seen in Python and JavaScript, from the perspective of a data visualizer. Where possible, a translation between the two languages is given.

## Method Chaining

A common JavaScript idiom is *method chaining*, popularized by its most popular library, jQuery, and much used in D3\. Method chaining involves returning an object from its own method in order to call another method on the result, using dot notation:

```
let sel = d3.select('#viz')
    .attr('width', '600px') 
    .attr('height', '400px')
    .style('background', 'lightgray');
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-1)

The `attr` method returns the D3 selection that called it, which is then used to call another `attr` method.

Method chaining is not much seen in Python, which generally advocates one statement per line in keeping with simplicity and readability.

## Enumerating a List

Often it’s useful to iterate through a list while keeping track of the item’s index. Python has the very handy built-in `enumerate` function for just this reason:

```
names = ['Alice', 'Bob', 'Carol']

for i, n in enumerate(names):
    print('%d: %s'%(i, n))

Out:
0: Alice
1: Bob
2: Carol
```

JavaScript’s list methods, such as `forEach` and the functional `map`, `reduce`, and `filter`, supply the iterated item and its index to the callback function:

```
let names = ['Alice', 'Bob', 'Carol'];

names.forEach(function(n, i){
    console.log(i + ': ' + n);
});

Out:
0: Alice
1: Bob
2: Carol
```

## Tuple Unpacking

One of the first cool tricks Python initiates come across uses tuple unpacking to switch variables:

```
(a, b) = (b, a)
```

Note that the brackets are optional. This can be put to more practical purpose as a way of reducing the temporary variables, such as in a Fibonacci function:

```
def fibonacci(n):
    x, y = 0, 1
    for i in range(n):
        print(x)
        x, y = y, x + y
# fibonacci(6) -> 0, 1, 1, 2, 3, 5
```

If you want to ignore one of the unpacked variables, use an underscore:

```
winner = 'Albert Einstein', 'Physics', 1921, 'Swiss'

name, _, _, nationality = winner
```

The JavaScript language is adapting rapidly and has recently acquired some very powerful [destructuring abilities](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment). With the addition of the *spread operator* (`...`) this enables some very succinct data manipulation:

```
let a, b, rem 

[a, b] = [1, 2]
# swap variables
[a, b] = [b, a]
# using the spread-operator
[a, b, ...rem] = [1, 2, 3, 4, 5, 6,] # rem = [3, 4, 5, 6]
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO12-1)

Unlike in Python you still need to declare any variables you are going to use.

## Collections

One of the most useful Python “batteries” is the `collections` module. This provides some specialized container datatypes to augment Python’s standard set. It has a `deque`, which provides a list-like container with fast appends and pops at either end; an `OrderedDict`, which remembers the order entries were added; a `defaultdict`, which provides a factory function to set the dictionary’s default; and a `Counter` container for counting hashable objects, among others. I find myself using the last three a lot. Here are a few examples:

```
from collections import Counter, defaultdict, OrderedDict

items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F']

cntr = Counter(items)
print(cntr)
cntr['C'] -=1
print(cntr)
Out:
Counter({'C': 3, 'A': 2, 'F': 2, 'B': 1, 'E': 1})
Counter({'A': 2, 'C': 2, 'F': 2, 'B': 1, 'E': 1})

d = defaultdict(int) 

for item in items:
    d[item] += 1 

d
Out:
defaultdict(<type 'int'>, {'A': 2, 'C': 3, 'B': 1, 'E': 1, 'F': 2})

OrderedDict(sorted(d.items(), key=lambda i: i[1])) 
Out:
OrderedDict([('B', 1), ('E', 1), ('A', 2), ('F', 2), ('C', 3)]) 
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-1)

Sets the dictionary default to an integer, with value 0 by default.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-2)

If the item-key doesn’t exist, its value is set to the default of 0 and 1 added to that.

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-3)

Gets the list of items in the dictionary `d` as key-value tuple pairs, sorts using the integer value, and then creates an `OrderedDict` with the sorted list.

[![4](assets/4.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-4)

The `OrderedDict` remembers the (sorted) order of the items as they were added to it.

You can get more details on the `collections` module from [here](https://docs.python.org/3/library/collections.xhtml).

If you want to replicate some of Python’s `collections` function using more conventional JavaScript libraries, underscore (or its functionally identical replacement lodash^([23](#ch01.xhtml_idm45252320929520))) is a good place to start. These libraries offer some enhanced functional programming utilities. Let’s take a quick look at this very handy tool.

## Underscore

Underscore is probably the most popular JavaScript library after the ubiquitous jQuery and offers a bevy of functional programming utilities for the JavaScript dataviz programmer. The easiest way to use underscore is to use a content delivery network (CDN) to load it remotely (these loads will be cached by your browser, making things very efficient for common libraries), like so:

```
<script src="https://cdnjs.cloudflare.com/ajax/libs/
             underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore has loads of useful functions. There is, for example, a `countBy` method, which serves the same purpose as the Python’s `collections` counter just discussed:

```
var items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items) 
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO14-1)

Now you see why the library is called underscore.

As we’ll now see, the inclusion in modern JavaScript of native functional methods (`map`, `reduce`, `filter`) and a `forEach` iterator for arrays has made underscore slightly less indispensable, but it still has some great utilities to augment vanilla JS. With a little chaining, you can produce extremely terse but very powerful code. Underscore was my gateway drug to functional programming in JavaScript, and the idioms are just as addictive today. Check out underscore’s repertoire of utilities [here](http://underscorejs.org/).

Let’s have a look at underscore in action, tackling a more involved task:

```
journeys = [
  {period:'morning', times:[44, 34, 56, 31]},
  {period:'evening', times:[35, 33],},
  {period:'morning', times:[33, 29, 35, 41]},
  {period:'evening', times:[24, 45, 27]},
  {period:'morning', times:[18, 23, 28]}
];

var groups = _.groupBy(journeys, 'period');
var mTimes = _.pluck(groups['morning'], 'times');
mTimes = _.flatten(mTimes); 
var average = function(l){
  var sum = _.reduce(l, function(a,b){return a+b},0);
  return sum/l.length;
};
console.log('Average morning time is ' + average(mTimes));
Out:
Average morning time is 33.81818181818182
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO15-1)

Our array of morning times arrays ([[44, 34, 56, 31], [33…]]) needs to be *flattened* into a a single array of numbers.

## Functional Array Methods and List Comprehensions

I find myself using underscore a lot less since the addition, with Ecmascript 5, of functional methods to JavaScript arrays. I don’t think I’ve used a conventional `for` loop since then, which, given the ugliness of JS `for` loops, is a very good thing.

Once you get used to processing arrays functionally, it’s hard to consider going back. Combined with JS’s anonymous functions, it makes for very fluid, expressive programming. It’s also an area where method chaining seems very natural. Let’s look at a highly contrived example:

```
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(function(o){ return o%2 }) 
  .map(function(o){ return o * o}) 
  .reduce(function(total, current){return total + next}); 

console.log('Sum of the odd squares is ' + sum);
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-1)

Filters the list for odd numbers (i.e., returning `1` for the modulus (%) 2 operation).

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-2)

`map` produces a new list by applying a function to each member (i.e., [1, 3, 5…] → [1, 9, 25…]).

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-3)

`reduce` processes the resultant mapped list in sequence, providing the current (in this case, summed) value (total) and the item value (next). By default, the initial value of the first argument (total) is 0.

Python’s powerful list comprehensions can emulate the previous example easily enough:

```
nums = range(10) 

odd_squares = [x * x for x in nums if x%2] 
sum(odd_squares) 
Out:
165
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-1)

Python has a handy built-in `range` function, which can also take a start, end, and step (e.g., range(2, 8, 2) → [2, 4, 6])

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-2)

The `if` condition tests for oddness of `x`, and any numbers passing this filter are squared and inserted into the list.

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-3)

Python also has a built-in and often used `sum` statement.

###### Tip

Python’s list comprehensions can use recursive control structures, such as applying a second `for`/`if` expression to the iterated items. Although this can create terse and powerful lines of code, it goes against the grain of Python’s readability and I discourage its use. Even simple list comprehensions are less than intuitive and, as much as it appeals to the leet hacker in all of us, you risk creating incomprehensible code.

Python’s list comprehensions work well for basic filtering and mapping. They do lack the convenience of JavaScript’s anonymous functions (which are fully fledged, with their own scope, control blocks, exception handling, etc.), but there are arguments against the use of anonymous functions. For example, they are not reusable and, being unnamed, they make it hard to follow exceptions and debug. See [here](http://bit.ly/1Yxkej3) for some persuasive arguments. Having said that, for libraries like D3, replacing the small, throwaway anonymous functions used to set DOM attributes and properties with named ones would be far too onerous and would just add to the boilerplate.

Python does have functional lambda expressions, which we’ll look at in the next section, but for full functional processing in Python by necessity and JavaScript for best practice, we can use named functions to increase our control scope. For our simple odd-squares example, named functions are a contrivance—but note that they increase the first-glance readability of the list comprehension, which becomes much more important as your functions get more complex.

```
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

With JavaScript, a similar contrivance can also increase readability and facilitate DRY code:^([24](#ch01.xhtml_idm45252320365264))

```
var isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

## Map, Reduce, and Filter with Python’s Lambdas

Although Python lacks anonymous functions, it does have *lambdas*, which are nameless expressions that take arguments. Though lacking the bells and whistles of JavaScript’s anonymous functions, these are a powerful addition to Python’s functional programming repertoire, especially when combined with its functional methods.

###### Note

Python’s functional built-ins (`map`, `reduce`, `filter` methods, and lambda expressions) have a checkered past. It’s no secret that the creator of Python wanted to remove them from the language. The clamor of disapproval led to their reluctant preservation. With the recent trend toward functional programming, this looks like a very good thing. They’re not perfect but are far better than nothing. And given JavaScript’s strong functional emphasis, they’re a good way to leverage skills acquired in that language.

Python’s lambdas take a number of parameters and return an operation on them, using a colon separator to define the function block, in much the same way that standard Python functions only pared to the bare essentials and with an implicit return. The following example shows a few lambdas employed in functional programming:

```
from functools import reduce # if using Python 3+

nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

odds = filter(lambda x: x % 2, nums)
odds_sq = map(lambda x: x * x, odds)
reduce(lambda x, y: x + y, odds_sq) 
Out:
165
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO18-1)

Here, the `reduce` method provides two arguments to the lambda, which uses them to return the expression after the colon.

## JavaScript Closures and the Module Pattern

One of the key concepts in JavaScript is that of the *closure*, which is essentially a nested function declaration that uses variables declared in an outer (but not global) scope that are *kept alive* after the function is returned. Closures allow for a number of very useful programming patterns and are a common feature of the language.

Let’s look at possibly the most common usage of closures and one we’ve already seen exploited in our module pattern ([Example 1-2](#ch01.xhtml_pyjs_module)): exposing a limited API while having access to essentially private member variables.

A simple example of a closure is this little counter:

```
function Counter(inc) {
  let count = 0;
  let add = function() { 
    count += inc;
    console.log('Current count: ' + count);
  }
  return add;
}

let inc2 = Counter(2); 
inc2(); 
Out:
Current count: 2
inc2();
Out:
Current count: 4
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-1)

The `add` function gets access to the essentially private, outer-scope `count` and `inc` variables.

[![2](assets/2.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-2)

This returns an `add` function with the closure variables, `count` (0) and `inc` (2).

[![3](assets/3.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-3)

Calling `inc2` calls `add`, updating the *closed* `count` variable.

We can extend the `Counter` to add a little API. This technique is the basis of JavaScript modules and many simple libraries, particularly when using script-based JavaScript ^([25](#ch01.xhtml_idm45252320042656)). In essence, it selectively exposes public methods while hiding private methods and variables, which is generally seen as good practice in the programming world:

```
function Counter(inc) {
  let count = 0;
  let api = {};
  api.add = function() {
    count += inc;
    console.log('Current count: ' + count);
  }
  api.sub = function() {
    count -= inc;
    console.log('Current count: ' + count)
  }
  api.reset = function() {
    count = 0;
    console.log('Count reset to 0')
  }

  return api;
}

cntr = Counter(3);
cntr.add() // Current count: 3
cntr.add() // Current count: 6
cntr.sub() // Current count: 3
cntr.reset() // Count reset to 0
```

Closures have all sorts of uses in JavaScript and I’d recommend getting your head around them—you’ll see them a lot as you start investigating other people’s code. These are three particularly good web articles that provide a lot of good use cases for closures:

*   [Mozilla’s introduction](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

*   [“JavaScript Module Pattern: In-Depth”](http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.xhtml) by Ben Cherry

*   [“Use Cases for JavaScript Closures”](https://msdn.microsoft.com/en-us/magazine/ff696765.aspx) by Juriy Zaytsev

Python has closures, but they are not used nearly as much as JavaScript’s, perhaps because of a few quirks that, though surmountable, make for some slightly awkward code. To demonstrate, [Example 1-7](#ch01.xhtml_pyjs_pyclosure_1) tries to replicate the previous JavaScript counter.

##### Example 1-7\. A first-pass attempt at a Python counter closure

```
def get_counter(inc):
    count = 0
    def add():
        count += inc
        print('Current count: ' + str(count))
    return add
```

If you create a counter with `get_counter` ([Example 1-7](#ch01.xhtml_pyjs_pyclosure_1)) and try to run it, you’ll get an `UnboundLocalError`:

```
cntr = get_counter(2)
cntr()
Out:
...
UnboundLocalError: local variable 'count' referenced before
assignment
```

Interestingly, although we can read the value of `count` within the `add` function (comment out the `count += inc` line to try it), attempts to change it throw an error. This is because attempts to assign a value to something in Python assume it is local in scope. There is no `count` local to the `add` function and so an error is thrown.

In Python 3, we can get around the error in [Example 1-7](#ch01.xhtml_pyjs_pyclosure_1) by using the `nonlocal` keyword to tell Python that `count` is in a nonlocal scope:

```
...
def add():
    nonlocal count
    count += inc
...
```

If you are obliged to use Python 2+ (please try and upgrade), we can use a little dictionary hack to allow mutation of our closed variables:

```
def get_counter(inc):
    vars = {'count': 0}
    def add():
        vars['count'] += inc
        print('Current count: ' + str(vars['count']))
    return add
```

This *hack* works because we are not assigning a new value to `vars` but are instead mutating an existing container, which is perfectly valid even if it is out of local scope.

As you can see, with a bit of effort, JavaScripters can transfer their closure skills to Python. The use cases are similar, but Python, being a richer language with lots of useful batteries included, has more options to apply to the same problem. Probably the most common use of closures is in Python’s decorators.

*Decorators* are essentially function wrappers that extend the function’s utility without having to alter the function itself. They’re a relatively advanced concept, but you can find a user-friendly introduction [on The Code Ship website](http://thecodeship.com/patterns/guide-to-python-function-decorators/).

## This Is That

One JavaScript hack you’ll see a lot of is a consequence of closures and the slippery `this` keyword. If you wish to refer to the outer-scoped `this` in a child function, you must use a proxy because the child’s `this` will be bound according to context. The convention is to use `that` to refer to `this`. The code is less confusing than the explanation:

```
function outer(bar){
   this.bar = bar;
   var that = this;
   function inner(baz){
       this.baz = baz * that.bar; 
       // ...
```

[![1](assets/1.png)](#ch01.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO20-1)

`that` refers to the outer function’s `this`.

This concludes my cherry-picked selection of patterns and hacks that I find myself using a lot in dataviz work. You’ll doubtless acquire your own, but I hope these give you a leg up.

# A Cheat Sheet

As a handy reference guide, Figures [1-2](#ch01.xhtml_build_cheat_basic) to [1-7](#ch01.xhtml_build_cheat_classes) include a set of cheat sheets to translate basic operations between Python and JavaScript.

![dvpj 0202](assets/dvpj_0202.png)

###### Figure 1-2\. Some basic syntax

![dvpj 0203](assets/dvpj_0203.png)

###### Figure 1-3\. Booleans

![dvpj 0204](assets/dvpj_0204.png)

###### Figure 1-4\. Loops and iterations

![dvpj 0205](assets/dvpj_0205.png)

###### Figure 1-5\. Conditionals

![dvpj 0206](assets/dvpj_0206.png)

###### Figure 1-6\. Containers

![dvpj 0207](assets/dvpj_0207.png)

###### Figure 1-7\. Classes and prototypes

# Summary

I hope this chapter has shown that JavaScript and Python have a lot of common syntax and that most common idioms and patterns from one of the languages can be expressed in the other without too much fuss. The meat and potatoes of programming, iteration, conditionals, and basic data manipulation is simple in both languages, and the translation of functions is straightforward. If you can program in one to any degree of competency, the threshold to entry for the other is low. That’s the huge appeal of these simple scripting languages, which have a lot of common heritage.

I provided a list of patterns, hacks, and idioms I find myself using frequently in dataviz work. I’m sure this list has its idiosyncrasies, but I’ve tried to tick the obvious boxes.

Treat this as part tutorial, part reference for the chapters to come. Anything not covered here will be dealt with when introduced.

^([1](#ch01.xhtml_idm45252337427584-marker)) One particularly annoying little gotcha is that while Python uses `pop` to remove a list item, it uses `append`—not `push`—to add an item. JavaScript uses `push` to add an item, whereas `append` is used to concatenate arrays.

^([2](#ch01.xhtml_idm45252338223232-marker)) The ascent of [node.js](https://nodejs.org/en/) has extended JavaScript to the server.

^([3](#ch01.xhtml_idm45252338730944-marker)) This is changing with libraries like [TensorFlowJS](https://github.com/tensorflow/tfjs) and [DanfoJS](https://github.com/opensource9ja/danfojs) (a JavaScript Pandas-alike based on TensorFlow), but JS is still well behind Python, R, and others.

^([4](#ch01.xhtml_idm45252336580240-marker)) This version is based on the [Qt GUI library](http://www.qt.io).

^([5](#ch01.xhtml_idm45252338004480-marker)) At the cost of a running a Python interpreter on the server.

^([6](#ch01.xhtml_idm45252325914288-marker)) The constraint of having to deliver JS scripts over the Web via HTTP is largely responsible for this.

^([7](#ch01.xhtml_idm45252325841728-marker)) This means any blocking-script-loading calls occur after the page’s HTML has rendered.

^([8](#ch01.xhtml_idm45252325506560-marker)) You can eliminate the possibility of a missing `var` by using the Ecmascript 5 `'use strict'` directive.

^([9](#ch01.xhtml_idm45252325414160-marker)) This is a good thing for reasons outlined in [PEP 3105](https://www.python.org/dev/peps/pep-3105/).

^([10](#ch01.xhtml_idm45252324549232-marker)) This is actually done by JavaScript compressors to reduce the file size of downloaded web pages.

^([11](#ch01.xhtml_idm45252324506160-marker)) The soft versus hard tab debate generates controversy, with much heat and little light. *PEP 8* stipulates spaces, which is good enough for me.

^([12](#ch01.xhtml_idm45252324504400-marker)) It could be two or even three spaces, but this number must be consistent throughout the module.

^([13](#ch01.xhtml_idm45252324280416-marker)) The quite fair assumption that JavaScript uses UTF-16 has been the cause of much bug-driven misery. See [here](https://mathiasbynens.be/notes/javascript-encoding) for an interesting analysis.

^([14](#ch01.xhtml_idm45252324278816-marker)) The change to Unicode strings in Python 3 is a big one. Given the confusion that often attends Unicode de/encoding, it’s worth reading [a little bit about it](https://docs.python.org/3/howto/unicode.xhtml). Python 2 used strings of bytes.

^([15](#ch01.xhtml_idm45252324262704-marker)) `parseInt` can do quite a bit more than round. For example, `parseInt(`*`12.5px`*`)` gives 12, first removing the *`px`* and then casting the string to a number. It also has a second `radix` argument to specify the base of the cast. See [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt) for the specifics.

^([16](#ch01.xhtml_idm45252324222352-marker)) Because all numbers in JavaScript are floating point, it can only support 53-bit integers. Using larger integers (such as the commonly used 64 bit) can result in discontinuous integers. See [*http://www.2ality.com/2012/07/large-integers.xhtml*](http://www.2ality.com/2012/07/large-integers.xhtml) for further information.

^([17](#ch01.xhtml_idm45252323933024-marker)) This makes iterating over their properties a little trickier than it might be. See [here](http://stackoverflow.com/questions/8312459/iterate-through-object-properties) for more details.

^([18](#ch01.xhtml_idm45252323759936-marker)) For the curious, there’s a nice summation [here](https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/).

^([19](#ch01.xhtml_idm45252323433776-marker)) This is one area where JS beats Python hands down and which finds many of us wishing for similar functionality in Python.

^([20](#ch01.xhtml_idm45252323430880-marker)) Added with Ecmascript 5 and available on all modern browsers.

^([21](#ch01.xhtml_idm45252322958320-marker)) I mentioned to a talented programmer friend that I was faced with the challenge of explaining prototypes to Python programmers and he pointed out that most JavaScripters could probably do with some pointers too. There’s a lot of truth in this and many JSers do manage to be productive by using prototypes in a *classy* way, hacking their way around the edge cases.

^([22](#ch01.xhtml_idm45252322268256-marker)) This is another reason to use Ecmascript 5’s `'use strict;'` injunction, which calls attention to such mistakes.

^([23](#ch01.xhtml_idm45252320929520-marker)) My personal choice for performance reasons.

^([24](#ch01.xhtml_idm45252320365264-marker)) Don’t Repeat Yourself (DRY) is a solid coding convention.

^([25](#ch01.xhtml_idm45252320042656-marker)) Modern JavaScript has proper modules which can import and export encapsulated variables. There is an overhead to using these as they currently require a build-phase to make ready for the browser.

# Chapter 2\. Reading and Writing Data with Python

One of the fundamental skills of any data visualizer is the ability to move data around. Whether your data is in an SQL database, a comma-separated-value (CSV) file, or in some more esoteric form, you should be comfortable reading the data, converting it, and writing it into a more convenient form if need be. One of Python’s great strengths is how easy it makes manipulating data in this way. The focus of this chapter is to bring you up to speed with this essential aspect of our dataviz toolchain.

This chapter is part tutorial, part reference, and sections of it will be referred to in later chapters. If you know the fundamentals of reading and writing Python data, you can cherry-pick parts of the chapter as a refresher.

# Easy Does It

I remember when I started programming back in the day (using low-level languages like C) how awkward data manipulation was. Reading from and writing to files was an annoying mixture of boilerplate code, hand-rolled kludges, and the like. Reading from databases was equally difficult, and as for serializing data, the memories are still painful. Discovering Python was a breath of fresh air. It wasn’t a speed demon, but opening a file was pretty much as simple as it could be:

```
file = open('data.txt')
```

Back then, Python made reading from and writing to files refreshingly easy, and its sophisticated string processing made parsing the data in those files just as easy. It even had an amazing module called Pickle that could serialize pretty much any Python object.

In the years since, Python has added robust, mature modules to its standard library that make dealing with CSV and JSON files, the standard for web dataviz work, just as easy. There are also some great libraries for interacting with SQL databases such as SQLAlchemy, my thoroughly recommended go-to. The newer NoSQL databases are also well served. MongoDB is the most popular of these newer document-based databases, and Python’s `pymongo` library, which is demonstrated later in the chapter, makes interacting with it a relative breeze.

# Passing Data Around

A good way to demonstrate how to use the key data-storage libraries is to pass a single data packet among them, reading and writing it as we go. This will give us an opportunity to see in action the key data formats and databases employed by data visualizers.

The data we’ll be passing around is probably the most commonly used in web visualizations, a list of dictionary-like objects (see [Example 2-1](#ch02.xhtml_data_dummydata)). This dataset is transferred to the browser in [JSON](https://en.wikipedia.org/wiki/JSON) form, which is, as we’ll see, easily converted from a Python dictionary.

##### Example 2-1\. Our target list of data objects

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
 {'category': 'Physics',
  'name': 'Paul Dirac',
  'nationality': 'British',
  'sex': 'male',
  'year': 1933},
 {'category': 'Chemistry',
  'name': 'Marie Curie',
  'nationality': 'Polish',
  'sex': 'female',
  'year': 1911}
]
```

We’ll start by creating a CSV file from the Python list shown in [Example 2-1](#ch02.xhtml_data_dummydata) as a demonstration of reading (opening) and writing system files.

The following sections assume you’re in a work directory with a *data* subdirectory at hand. You can run the code from a Python interpreter or file.

# Working with System Files

In this section, we’ll create a CSV file from a Python list of dictionaries ([Example 2-1](#ch02.xhtml_data_dummydata)). Typically, you would do this using the `csv` module, which we’ll demonstrate after this section, so this is just a way of demonstrating basic Python file manipulation.

First let’s open a new file, using `w` as a second argument to indicate we’ll be writing data to it.

```
f = open('data/nobel_winners.csv', 'w')
```

Now we’ll create our CSV file from the `nobel_winners` dictionary ([Example 2-1](#ch02.xhtml_data_dummydata)):

```
cols = nobel_winners[0].keys() 
cols = sorted(cols) 

with open('data/nobel_winners.csv', 'w') as f: 
    f.write(','.join(cols) + '\n') 

    for o in nobel_winners:
        row = [str(o[col]) for col in cols] 
        f.write(','.join(row) + '\n')
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-1)

Gets our data columns from the keys of the first object (i.e., `['category', 'name', ... ]`).

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-2)

Sorts the columns in alphabetical order.

[![3](assets/3.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-3)

Uses Python’s `with` statement to guarantee the file is closed on leaving the block or if any exceptions occur.

[![4](assets/4.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-4)

`join` creates a concatenated string from a list of strings (`cols` here), joined by the initial string (i.e., “category,name,..”).

[![5](assets/5.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-5)

Creates a list using the column keys to the objects in `nobel_winners`.

Now that we’ve created our CSV file, let’s use Python to read it and make sure everything is correct:

```
with open('data/nobel_winners.csv') as f:
    for line in f.readlines():
        print(line)

Out:
category,name,nationality,sex,year
Physics,Albert Einstein,Swiss,male,1921
Physics,Paul Dirac,British,male,1933
Chemistry,Marie Curie,Polish,female,1911
```

As the previous output shows, our CSV file is well formed. Let’s use Python’s built-in `csv` module to first read it and then create a CSV file the right way.

# CSV, TSV, and Row-Column Data Formats

Comma-separated values (CSV) or their tab-separated cousins (TSV) are probably the most ubiquitous file-based data formats and, as a data visualizer, these will often be the forms you’ll receive to work your magic with. Being able to read and write CSV files and their various quirky variants, such as pipe- or semicolon-separated or those using *`* in place of the standard double quotes, is a fundamental skill; Python’s `csv` module is capable of doing pretty much all your heavy lifting here. Let’s put it through its paces reading and writing our `nobel_winners` data:

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

Writing our `nobel_winners` data (see [Example 2-1](#ch02.xhtml_data_dummydata)) to a CSV file is a pretty simple affair. `csv` has a dedicated `DictWriter` class that will turn our dictionaries into CSV rows. The only piece of explicit bookkeeping we have to do is write a header to our CSV file, using the keys of our dictionaries as fields (i.e., “category, name, nationality, sex”):

```
import csv

with open('data/nobel_winners.csv', 'w') as f:
    fieldnames = nobel_winners[0].keys() 
    fieldnames = sorted(fieldnames) 
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader() 
    for w in nobel_winners:
        writer.writerow(w)
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-1)

You need to explicitly tell the writer which `fieldnames` (in this case, the `'category'`, `'name'`, etc., keys) to use.

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-2)

We’ll sort the CSV header fields alphabetically for readability.

[![3](assets/3.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-3)

Writes the CSV-file header (“category,name,…”).

You’ll probably be reading CSV files more often than writing them.^([1](#ch02.xhtml_idm45252318985296)) Let’s read back the *nobel_winners.csv* file we just wrote.

If you just want to use `csv` as a superior and eminently adaptable file line-reader, a couple of lines will produce a handy iterator, which can deliver your CSV rows as lists of strings:

```
with open('data/nobel_winners.csv') as f:
    reader = csv.reader(f)
    for row in reader: 
        print(row)

Out:
['category', 'name', 'nationality', 'sex', 'year']
['Physics', 'Albert Einstein', 'Swiss', 'male', '1921']
['Physics', 'Paul Dirac', 'British', 'male', '1933']
['Chemistry', 'Marie Curie', 'Polish', 'female', '1911']
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO3-1)

Iterates over the `reader` object, consuming the lines in the file.

Note that the numbers are read in string form. If you want to manipulate them numerically, you’ll need to convert any numeric columns to their respective type, which is integer years in this case.

A more convenient way to consume CSV data is to convert the rows into Python dictionaries. This *record* form is also the one we are using as our conversion target (a `list` of `dict`s). `csv` has a handy `DictReader` for just this purpose:

```
import csv

with open('data/nobel_winners.csv') as f:
    reader = csv.DictReader(f)
    nobel_winners = list(reader) 

nobel_winners

Out:
[{'category': 'Physics', 'nationality': 'Swiss', \
 'year': '1921', 'name': 'Albert Einstein', 'sex': 'male'},
{'category': 'Physics', 'nationality': 'British', \
 'year': '1933', 'name': 'Paul Dirac', 'sex': 'male'},
{'category': 'Chemistry', 'nationality': 'Polish', \
 'year': '1911', 'name': 'Marie Curie', 'sex': 'female'}]
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO4-1)

Inserts all of the `reader` items into a list.

As the output shows, we just need to cast the `dict`s year attributes to integers to make `nobel_winners` conform to the chapter’s target data ([Example 2-1](#ch02.xhtml_data_dummydata)), thus:

```
for w in nobel_winners:
    w['year'] = int(w['year'])
```

The `csv` readers don’t infer datatypes from your file, and instead interpret everything as a string. Pandas, Python’s preeminent data-hacking library, will try to guess the correct type of the data columns, usually successfully. We’ll see this in action in the later dedicated Pandas chapters.

`csv` has a few useful arguments to help parse members of the CSV family:

`dialect`

By default, `'excel'`; specifies a set of dialect-specific parameters. `excel-tab` is a sometimes used alternative.

`delimiter`

Files are usually comma-separated, but they could use `|`, `:` or `' '` instead.

`quotechar`

By default, double quotes are used, but you occasionally find `|` or `` ` `` instead.

You can find the full set of `csv` parameters in the [online Python docs](https://docs.python.org/3/library/csv.xhtml#csv-fmt-params).

Now that we’ve successfully written and read our target data using the `csv` module, let’s pass on our CSV-derived `nobel_winners` `dict` to the `json` module.

# JSON

In this section we’ll write and read our `nobel_winners` data using Python’s `json` module. Let’s remind ourselves of the data we’re using:

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

For data primitives such as strings, integers, and floats, Python dictionaries are easily saved (or *dumped*, in the JSON vernacular) into JSON files, using the `json` module. The `dump` method takes a Python container and a file pointer, saving the former to the latter:

```
import json

with open('data/nobel_winners.json', 'w') as f:
     json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()

Out: '[{"category": "Physics", "name": "Albert Einstein",
"sex": "male", "person_data": {"date of birth": "14th March
1879", "date of death": "18th April 1955"}, "year": 1921,
"nationality": "Swiss"}, {"category": "Physics",
"nationality": "British", "year": 1933, "name": "Paul Dirac",
"sex": "male"}, {"category": "Chemistry", "nationality":
"Polish", "year": 1911, "name": "Marie Curie", "sex":
"female"}]'
```

Reading (or loading) a JSON file is just as easy. We just pass the opened JSON file to the `json` module’s `load` method:

```
import json

with open('data/nobel_winners.json') as f:
    nobel_winners = json.load(f)

nobel_winners
Out:
[{u'category': u'Physics',
  u'name': u'Albert Einstein',
  u'nationality': u'Swiss',
  u'sex': u'male',
  u'year': 1921}, 
...
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO5-1)

Note that, unlike in our CSV file conversion, the integer type of the year column is preserved.

`json` has the methods `loads` and `dumps`, which are counterparts to the file access methods, loading JSON strings to Python containers and dumping Python containers to JSON strings.

## Dealing with Dates and Times

Trying to dump a `datetime` object to `json` produces a `TypeError`:

```
from datetime import datetime

json.dumps(datetime.now())
Out:
...
TypeError: datetime.datetime(2021, 9, 13, 10, 25, 52, 586792)
is not JSON serializable
```

When serializing simple datatypes such as strings or numbers, the default `json` encoders and decoders are fine. But for more specialized data such as dates, you will need to do your own encoding and decoding. This isn’t as hard as it sounds and quickly becomes routine. Let’s first look at encoding your Python [`datetime`s](https://docs.python.org/3/library/datetime.xhtml#datetime-objects) into sensible JSON strings.

The easiest way to encode Python data containing `datetime`s is to create a custom encoder like the one shown in [Example 2-2](#ch02.xhtml_data_json_time), which is provided to the `json.dumps` method as a `cls` argument. This encoder is applied to each object in your data in turn and converts dates or datetimes to their ISO-format string (see [“Dealing with Dates, Times, and Complex Data”](#ch02.xhtml_sect_datetimes)).

##### Example 2-2\. Encoding a Python datetime to JSON

```
import datetime
from dateutil import parser
import json

class JSONDateTimeEncoder(json.JSONEncoder): 
    def default(self, obj):
        if isinstance(obj, (datetime.date, datetime.datetime)): 
            return obj.isoformat()
        else:
            return json.JSONEncoder.default(self, obj)

def dumps(obj):
    return json.dumps(obj, cls=JSONDateTimeEncoder) 
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-1)

Subclasses a `JSONEncoder` in order to create customized date-handling one.

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-2)

Tests for a `datetime` object and if true, returns the `isoformat` of any dates or datetimes (e.g., *2021-11-16T16:41:14.650802*).

[![3](assets/3.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-3)

Uses the `cls` argument to set a custom date encoder.

Let’s see how our new `dumps` method copes with some `datetime` data:

```
now_str = dumps({'time': datetime.datetime.now()})
now_str
Out:
'{"time": "2021-11-16T16:41:14.650802"}'
```

The `time` field is correctly converted into an ISO-format string, ready to be decoded into a JavaScript `Date` object (see [“Dealing with Dates, Times, and Complex Data”](#ch02.xhtml_sect_datetimes) for a demonstration).

While you could write a generic decoder to cope with date strings in arbitrary JSON files,^([2](#ch02.xhtml_idm45252317922176)) it’s probably not advisable. Date strings come in so many weird and wonderful varieties that this is a job best done by hand on what is pretty much always a known dataset.

The venerable `strptime` method, part of the `datetime.datetime` package, is good for the job of turning a time string in a known format into a Python `datetime` instance:

```
In [0]: from datetime import datetime

In [1]: time_str = '2021/01/01 12:32:11'

In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S') 

In [3]: dt
Out[2]: datetime.datetime(2021, 1, 1, 12, 32, 11)
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO7-1)

`strptime` tries to match the time string to a format string using various directives such as `%Y` (year with century) and `%H` (hour as a zero-padded decimal number). If successful, it creates a Python `datetime` instance. See [the Python docs](https://docs.python.org/3/library/datetime.xhtml#strftime-and-strptime-behavior) for a full list of the directives available.

If `strptime` is fed a time string that does not match its format, it throws a handy `ValueError`:

```
dt = datetime.strptime('1/2/2021 12:32:11', '%Y/%m/%d %H:%M:%S')
-----------------------------------------------------------
ValueError                Traceback (most recent call last)
<ipython-input-111-af657749a9fe> in <module>()
----> 1 dt = datetime.strptime('1/2/2021 12:32:11',\
    '%Y/%m/%d %H:%M:%S')
...
ValueError: time data '1/2/2021 12:32:11' does not match
            format '%Y/%m/%d %H:%M:%S'
```

So to convert date fields of a known format into `datetime`s for a `data` list of dictionaries, you could do something like this:

```
data = [
    {'id': 0, 'date': '2020/02/23 12:59:05'},
    {'id': 1, 'date': '2021/11/02 02:32:00'},
    {'id': 2, 'date': '2021/23/12 09:22:30'},
]

for d in data:
     try:
         d['date'] = datetime.strptime(d['date'],\
           '%Y/%m/%d %H:%M:%S')
     except ValueError:
         print('Oops! - invalid date for ' + repr(d))
Out:
Oops! - invalid date for {'id': 2, 'date': '2021/23/12 09:22:30'}
```

Now that we’ve dealt with the two most popular data file formats, let’s shift to the big guns and see how to read our data from and write our data to SQL and NoSQL databases.

# SQL

For interacting with an SQL database, SQLAlchemy is the most popular and, in my opinion, best Python library. It allows you to use raw SQL instructions if speed and efficiency is an issue, but also provides a powerful object-relational mapping (ORM) that allows you to operate on SQL tables using a high-level, Pythonic API, treating them essentially as Python classes.

Reading and writing data using SQL while allowing the user to treat that data as a Python container is a complicated process, and though SQLAlchemy is considerably more user-friendly than a low-level SQL engine, it is still a fairly complex library. I’ll cover the basics here, using our data as a target, but encourage you to spend a little time reading some of the rather excellent documentation on [SQLAlchemy](http://www.sqlalchemy.org/library.xhtml#reference). Let’s remind ourselves of the `nobel_winners` dataset we’re aiming to write and read:

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

Let’s first write our target data to an SQLite file using SQLAlchemy, starting by creating the database engine.

## Creating the Database Engine

The first thing you need to do when starting an SQLAlchemy session is to create a database engine. This engine will establish a connection with the database in question and perform any conversions needed to the generic SQL instructions generated by SQLAlchemy and the data being returned.

There are engines for pretty much every popular database, as well as a *memory* option, which holds the database in RAM, allowing fast access for testing.^([3](#ch02.xhtml_idm45252317433008)) The great thing about these engines is that they are interchangeable, which means you could develop your code using the convenient file-based SQLite database and then switch during production to something a little more industrial, such as Postgresql, by changing a single config string. Check [SQLAlchemy](https://docs.sqlalchemy.org/en/14/core/engines.xhtml) for the full list of engines available.

The form for specifying a database URL is:

```
dialect+driver://username:password@host:port/database
```

So, to connect to a `'nobel_winners'` MySQL database running on localhost requires something like the following. Note that `create_engine` does not actually make any SQL requests at this point, but merely sets up the framework for doing so.^([4](#ch02.xhtml_idm45252317426848))

```
engine = create_engine(\
           'mysql://kyran:mypsswd@localhost/nobel_winners')
```

We’ll use a file-based SQLite database, setting the `echo` argument to `True`, which will output any SQL instructions generated by SQLAlchemy. Note the use of three backslashes after the colon:

```
from sqlalchemy import create_engine

engine = create_engine(\
            'sqlite:///data/nobel_winners.db', echo=True)
```

SQLAlchemy offers various ways to engage with databases, but I recommend using the more recent declarative style unless there are good reasons to go with something more low-level and fine-grained. In essence, with declarative mapping, you subclass your Python SQL-table classes from a base, and SQLAlchemy introspects their structure and relationships. See [SQLAlchemy](http://bit.ly/1tu8qlU) for more details.

## Defining the Database Tables

We first create a `Base` class using `declarative_base`. This base will be used to create table classes, from which SQLAlchemy will create the database’s table schemas. You can use these table classes to interact with the database in a fairly Pythonic fashion:

```
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

Note that most SQL libraries require you to formally define table schemas. This is in contrast to such schema-less NoSQL variants as MongoDB. We’ll take a look at the Dataset library later in this chapter, which enables schemaless SQL.

Using this `Base`, we define our various tables—in our case, a single `Winner` table. [Example 2-3](#ch02.xhtml_data_sql_base) shows how to subclass `Base` and use SQLAlchemy’s datatypes to define a table schema. Note the `__tablename__` member, which will be used to name the SQL table and as a keyword to retrieve it, and the optional custom `__repr__` method, which will be used when printing a table row.

##### Example 2-3\. Defining an SQL database table

```
from sqlalchemy import Column, Integer, String, Enum
// ...

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True)
    category = Column(String)
    name = Column(String)
    nationality = Column(String)
    year = Column(Integer)
    sex = Column(Enum('male', 'female'))
    def __repr__(self):
        return "<Winner(name='%s', category='%s', year='%s')>"\
%(self.name, self.category, self.year)
```

Having declared our `Base` subclass in [Example 2-3](#ch02.xhtml_data_sql_base), we supply its `metadata` `create_all` method with our database engine to create our database.^([5](#ch02.xhtml_idm45252317187424)) Because we set the `echo` argument to `True` when creating the engine, we can see the SQL instructions generated by SQLAlchemy from the command line:

```
Base.metadata.create_all(engine)

2021-11-16 17:58:34,700 INFO sqlalchemy.engine.Engine BEGIN (implicit)
...
CREATE TABLE winners (
	id INTEGER NOT NULL,
	category VARCHAR,
	name VARCHAR,
	nationality VARCHAR,
	year INTEGER,
	sex VARCHAR(6),
	PRIMARY KEY (id)
)...
2021-11-16 17:58:34,742 INFO sqlalchemy.engine.Engine COMMIT
```

With our new `winners` table declared, we can start adding winner instances to it.

## Adding Instances with a Session

Now that we have created our database, we need a session to interact with:

```
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

We can now use our `Winner` class to create instances and table rows and add them to the session:

```
albert = Winner(**nobel_winners[0]) 
session.add(albert)
session.new 
Out:
IdentitySet([<Winner(name='Albert Einstein', category='Physics',
             year='1921')>])
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-1)

Python’s handy ** operator unpacks our first `nobel_winners` member into key-value pairs: `(name='Albert Einstein', category='Physics'...)`.

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-2)

`new` is the set of any items that have been added to this session.

Note that all database insertions and deletions take place in Python. It’s only when we use the `commit` method that the database is altered.

###### Tip

Use as few commits as possible, allowing SQLAlchemy to work its magic behind the scenes. When you commit, your various database manipulations should be summarized by SQLAlchemy and communicated in an efficient fashion. Commits involve establishing a database handshake and negotiating transactions, which is often a slow process and one you want to limit as much as possible, leveraging SQLAlchemy’s bookkeeping abilities to full advantage.

As the `new` method shows, we have added a `Winner` to the session. We can remove the object using `expunge`, leaving an empty `IdentitySet`:

```
session.expunge(albert) 
session.new
Out:
IdentitySet([])
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO9-1)

Remove the instance from the session (there is an `expunge_all` method that removes all new objects added to the session).

At this point, no database insertions or deletions have taken place. Let’s add all the members of our `nobel_winners` list to the session and commit them to the database:

```
winner_rows = [Winner(**w) for w in nobel_winners]
session.add_all(winner_rows)
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:BEGIN (implicit)
...
INFO:sqlalchemy.engine.base.Engine:INSERT INTO winners (name,
category, year, nationality, sex) VALUES (?, ?, ?, ?, ?)
INFO:sqlalchemy.engine.base.Engine:(u'Albert Einstein',
u'Physics', 1921, u'Swiss', u'male')
...
INFO:sqlalchemy.engine.base.Engine:COMMIT
```

Now that we’ve committed our `nobel_winners` data to the database, let’s see what we can do with it and how to recreate the target list in [Example 2-1](#ch02.xhtml_data_dummydata).

## Querying the Database

To access data, you use the `session`’s `query` method, the result of which can be filtered, grouped, and intersected, allowing the full range of standard SQL data retrieval. You can check out available querying methods in the [SQLAlchemy docs](http://docs.sqlalchemy.org/en/rel_1_0/orm/query.xhtml). For now, I’ll quickly run through some of the most common queries on our Nobel dataset.

Let’s first count the number of rows in our winners’ table:

```
session.query(Winner).count()
Out:
3
```

Next, let’s retrieve all Swiss winners:

```
result = session.query(Winner).filter_by(nationality='Swiss') 
list(result)
Out:
[<Winner(name='Albert Einstein', category='Physics',\
  year='1921')>]
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO10-1)

`filter_by` uses keyword expressions; its SQL expressions counterpart is `filter`—for example, `filter(Winner.nationality ==` *`Swiss`*`)`.

Now let’s get all non-Swiss Physics winners:

```
result = session.query(Winner).filter(\
             Winner.category == 'Physics', \
             Winner.nationality != 'Swiss')
list(result)
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

Here’s how to get a row based on ID number:

```
session.query(Winner).get(3)
Out:
<Winner(name='Marie Curie', category='Chemistry', year='1911')>
```

Now let’s retrieve winners ordered by year:

```
res = session.query(Winner).order_by('year')
list(res)
Out:
[<Winner(name='Marie Curie', category='Chemistry',\
year='1911')>,
 <Winner(name='Albert Einstein', category='Physics',\
year='1921')>,
 <Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

To reconstruct our target list requires a little effort converting the `Winner` objects returned by our session query into Python `dict`s. Let’s write a little function to create a `dict` from an SQLAlchemy class. We’ll use a little table introspection to get the column labels (see [Example 2-4](#ch02.xhtml_data_to_dict)).

##### Example 2-4\. Converts an SQLAlchemy instance to a dict

```
def inst_to_dict(inst, delete_id=True):
    dat = {}
    for column in inst.__table__.columns: 
        dat[column.name] = getattr(inst, column.name)
    if delete_id:
        dat.pop('id') 
    return dat
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO11-1)

Accesses the instance’s table class to get a list of column objects.

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO11-2)

If `delete_id` is true, remove the SQL primary ID field.

We can use [Example 2-4](#ch02.xhtml_data_to_dict) to reconstruct our `nobel_winners` target list:

```
winner_rows = session.query(Winner)
nobel_winners = [inst_to_dict(w) for w in winner_rows]
nobel_winners
Out:
[{'category': u'Physics',
  'name': u'Albert Einstein',
  'nationality': u'Swiss',
  'sex': u'male',
  'year': 1921},
  ...
]
```

You can update database rows easily by changing the property of their reflected objects:

```
marie = session.query(Winner).get(3) 
marie.nationality = 'French'
session.dirty 
Out:
IdentitySet([<Winner(name='Marie Curie', category='Chemistry',
year='1911')>])
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-1)

Fetches Marie Curie, nationality Polish.

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-2)

`dirty` shows any changed instances not yet committed to the database.

Let’s commit `Marie`’s changes and check that her nationality has changed from Polish to French:

```
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:UPDATE winners SET
nationality=? WHERE winners.id = ?
INFO:sqlalchemy.engine.base.Engine:('French', 3)
...

session.dirty
Out:
IdentitySet([])

session.query(Winner).get(3).nationality
Out:
'French'
```

In addition to updating database rows, you can delete the results of a query:

```
session.query(Winner).filter_by(name='Albert Einstein').delete()
Out:
INFO:sqlalchemy.engine.base.Engine:DELETE FROM winners WHERE
winners.name = ?
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',)
1

list(session.query(Winner))
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>,
 <Winner(name='Marie Curie', category='Chemistry',\
 year='1911')>]
```

You can also drop the whole table if required, using the declarative class’s `__table__` attribute:

```
Winner.__table__.drop(engine)
```

In this section, we’ve dealt with a single winners table, without any foreign keys or relationship to any other tables, akin to a CSV or JSON file. SQLAlchemy adds the same level of convenience in dealing with many-to-one, one-to-many, and other database table relationships as it does to basic querying using implicit joins, by supplying the `query` method with more than one table class or explicitly using the query’s `join` method. Check out the examples [in the SQLAlchemy docs](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.xhtml#querying-with-joins) for more details.

## Easier SQL with Dataset

One library I’ve found myself using a fair deal recently is [Dataset](https://dataset.readthedocs.org/en/latest/), a module designed to make working with SQL databases a little easier and more Pythonic than existing powerhouses like SQLAlchemy.^([6](#ch02.xhtml_idm45252315846432)) Dataset tries to provide the same degree of convenience you get when working with schema-less NoSQL databases such as MongoDB by removing a lot of the formal boilerplate, such as schema definitions, which are demanded by the more conventional libraries. Dataset is built on top of SQLAlchemy, which means it works with pretty much all major databases and can exploit the power, robustness, and maturity of that best-of-breed library. Let’s see how it deals with reading and writing our target dataset (from [Example 2-1](#ch02.xhtml_data_dummydata)).

Let’s use the SQLite *nobel_winners.db* database we’ve just created to put Dataset through its paces. First we connect to our SQL database, using the same URL/file format as SQLAlchemy:

```
import dataset

db = dataset.connect('sqlite:///data/nobel_winners.db')
```

To get our list of winners, we grab a table from our `db` database, using its name as a key, and then use the `find` method without arguments to return all winners:

```
wtable = db['winners']
winners = wtable.find()
winners = list(winners)
winners
Out:
[OrderedDict([(u'id', 1), (u'name', u'Albert Einstein'),
 (u'category', u'Physics'), (u'year', 1921), (u'nationality',
 u'Swiss'), (u'sex', u'male')]), OrderedDict([(u'id', 2),
 (u'name', u'Paul Dirac'), (u'category', u'Physics'),
 (u'year', 1933), (u'nationality', u'British'), (u'sex',
 u'male')]), OrderedDict([(u'id', 3), (u'name', u'Marie
 Curie'), (u'category', u'Chemistry'), (u'year', 1911),
 (u'nationality', u'Polish'), (u'sex', u'female')])]
```

Note that the instances returned by Dataset’s `find` method are `OrderedDict`s. These useful containers are an extension of Python’s `dict` class and behave just like dictionaries except that they remember the order in which items were inserted, meaning you can guarantee the result of iteration, pop the last item inserted, and more. This is a very handy additional functionality.

###### Tip

One of the most useful Python “batteries” for data-mungers is `collections`, which is where `Dataset`’s `OrderedDict`s come from. The `defaultdict` and `Counter` classes are particularly useful. Check out what’s available in the [Python docs](https://docs.python.org/3/library/collections.xhtml).

Let’s recreate our winners table with `Dataset`, first dropping the existing one:

```
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
Out:
[]
```

To recreate our dropped winners table, we don’t need to define a schema as with SQLAlchemy (see [“Defining the Database Tables”](#ch02.xhtml_sql_schema)). Dataset will infer that from the data we add, doing all the SQL creation implicitly. This is the kind of convenience one is used to when working with collection-based NoSQL databases. Let’s use our `nobel_winners` dataset ([Example 2-1](#ch02.xhtml_data_dummydata)) to insert some winner dictionaries. We use a database transaction and the `with` statement to efficiently insert our objects and then commit them.^([7](#ch02.xhtml_idm45252315519280))

```
with db as tx: 
     tx['winners'].insert_many(nobel_winners)
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO13-1)

Use the `with` statement to guarantee the transaction `tx` is committed to the database.

Let’s check that everything has gone well:

```
list(db['winners'].find())
Out:
[OrderedDict([(u'id', 1), (u'name', u'Albert Einstein'),
(u'category', u'Physics'), (u'year', 1921), (u'nationality',
u'Swiss'), (u'sex', u'male')]),
...
]
```

The winners have been correctly inserted and their order of insertion preserved by the `OrderedDict`.

Dataset is great for basic SQL-based work, particularly retrieving data you might wish to process or visualize. For more advanced manipulation, it allows you to drop down into SQLAlchemy’s core API using the `query` method.

Now that we’ve covered the basics of working with SQL databases, let’s see how Python makes working with the most popular NoSQL database just as painless.

# MongoDB

Document-centric datastores like MongoDB offer a lot of convenience to data wranglers. As with all tools, there are good and bad use cases for NoSQL databases. If you have data that has already been refined and processed and don’t anticipate needing SQL’s powerful query language based on optimized table joins, MongoDB will probably prove easier to work with initially. MongoDB is a particularly good fit for web dataviz because it uses binary JSON (BSON) as its data format. An extension of JSON, BSON can deal with binary data and `datetime` objects, and plays very nicely with JavaScript.

Let’s remind ourselves of the target dataset we’re aiming to write and read:

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'sex': 'male',
  'year': 1921},
  ...
]
```

Creating a MongoDB collection with Python is the work of a few lines:

```
from pymongo import MongoClient

client = MongoClient() 
db = client.nobel_prize 
coll = db.winners 
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-1)

Creates a Mongo client, using the default host and ports.

[![2](assets/2.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-2)

Creates or accesses the `nobel_prize` database.

[![3](assets/3.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-3)

If a *winners* collection exists, this will retrieve it; otherwise (as in our case), it creates it.

MongoDB databases run on localhost port 27017 by default but could be anywhere on the Web. They also take an optional username and password. [Example 2-5](#ch02.xhtml_data_get_mongo) shows how to create a simple utility function to access our database, with standard defaults.

##### Example 2-5\. Accessing a MongoDB database

```
from pymongo import MongoClient

def get_mongo_database(db_name, host='localhost',\
                       port=27017, username=None, password=None):
    """ Get named database from MongoDB with/out authentication """
    # make Mongo connection with/out authentication
    if username and password:
        mongo_uri = 'mongodb://%s:%s@%s/%s'%\ 
        (username, password, host, db_name)
        conn = MongoClient(mongo_uri)
    else:
        conn = MongoClient(host, port)

    return conn[db_name]
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO15-1)

We specify the database name in the MongoDB URI (Uniform Resource Identifier) as the user may not have general privileges for the database.

We can now create a Nobel Prize database and add our target dataset ([Example 2-1](#ch02.xhtml_data_dummydata)). Let’s first get a winners collection, using the string constants for access:

```
db = get_mongo_database(DB_NOBEL_PRIZE)
coll = db[COLL_WINNERS]
```

Inserting our Nobel Prize dataset is then as easy as can be:

```
coll.insert_many(nobel_winners)
coll.find()
Out:
[{'_id': ObjectId('61940b7dc454e79ffb14cd25'),
  'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'year': 1921,
  'sex': 'male'},
 {'_id': ObjectId('61940b7dc454e79ffb14cd26'),
 ...
```

The resulting array of `ObjectId`s can be used for future retrieval, but MongoDB has already left its stamp on our `nobel_winners` list, adding a hidden `id` property.^([8](#ch02.xhtml_idm45252314939280))

###### Tip

MongoDB’s `ObjectId`s have quite a bit of hidden functionality, being a lot more than a simple random identifier. You can, for example, get the generation time of the `ObjectId`, which gives you access to a handy timestamp:

```
import bson
oid = bson.ObjectId()
oid.generation_time
Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
```

Find the full details in the [MongoDB BSON documentation](https://www.mongodb.com/basics/bson).

Now that we’ve got some items in our winners collection, MongoDB makes finding them very easy, with its `find` method taking a dictionary query:

```
res = coll.find({'category':'Chemistry'})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d6'),
  u'category': u'Chemistry',
  u'name': u'Marie Curie',
  u'nationality': u'Polish',
  u'sex': u'female',
  u'year': 1911}]
```

There are a number of special dollar-prefixed operators that allow for sophisticated querying. Let’s find all the winners after 1930 using the `$gt` (greater-than) operator:

```
res = coll.find({'year': {'$gt': 1930}})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d5'),
  u'category': u'Physics',
  u'name': u'Paul Dirac',
  u'nationality': u'British',
  u'sex': u'male',
  u'year': 1933}]
```

You can also use Boolean expression, for instance, to find all winners after 1930 or all female winners:

```
res = coll.find({'$or':[{'year': {'$gt': 1930}},\
{'sex':'female'}]})
list(res)
Out:
[{u'_id': ObjectId('55f8326f26a7112e547879d5'),
  u'category': u'Physics',
  u'name': u'Paul Dirac',
  u'nationality': u'British',
  u'sex': u'male',
  u'year': 1933},
 {u'_id': ObjectId('55f8326f26a7112e547879d6'),
  u'category': u'Chemistry',
  u'name': u'Marie Curie',
  u'nationality': u'Polish',
  u'sex': u'female',
  u'year': 1911}]
```

You can find the full list of available query expressions in the [MongoDB documentation](http://bit.ly/1Yxn5c1).

As a final test, let’s turn our new *winners* collection back into a Python list of dictionaries. We’ll create a utility function for the task:

```
def mongo_coll_to_dicts(dbname='test', collname='test',\
                        query={}, del_id=True, **kw): 

    db = get_mongo_database(dbname, **kw)
    res = list(db[collname].find(query))

    if del_id:
        for r in res:
            r.pop('_id')

    return res
```

[![1](assets/1.png)](#ch02.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO16-1)

An empty `query dict {}` will find all documents in the collection. `del_id` is a flag to remove MongoDB’s `ObjectId`s from the items by default.

We can now create our target dataset:

```
mongo_coll_to_dicts(DB_NOBEL_PRIZE, COLL_WINNERS)
Out:
[{u'category': u'Physics',
  u'name': u'Albert Einstein',
  u'nationality': u'Swiss',
  u'sex': u'male',
  u'year': 1921},
  ...
]
```

MongoDB’s schema-less databases are great for fast prototyping in solo work or small teams. There will probably come a point, particularly with large code bases, when a formal schema becomes a useful reference and sanity check; and when you are choosing a data model, the ease with which document forms can be adapted is a bonus. Being able to pass Python dictionaries as queries to PyMongo and having access to client-side generated `ObjectId`s are a couple of other conveniences.

We’ve now passed the `nobel_winners` data in [Example 2-1](#ch02.xhtml_data_dummydata) through all our required file formats and databases. Let’s consider the special case of dealing with dates and times before summing up.

# Dealing with Dates, Times, and Complex Data

The ability to deal comfortably with dates and times is fundamental to dataviz work but can be quite tricky. There are many ways to represent a date or datetime as a string, each one requiring a separate encoding or decoding. For this reason it’s good to settle on one format in your own work and encourage others to do the same. I recommend using the [International Standard Organization (ISO) 8601 time format](http://bit.ly/1OcC731) as your string representation for dates and times, and using the [Coordinated Universal Time (UTC) form](http://bit.ly/1rtmDOT).^([9](#ch02.xhtml_idm45252314370224)) Here’s a few examples of ISO 8601 date and datetime strings:

| 2021-09-23 | A date (Python/C format code `'%Y-%m-%d'`) |
| 2021-09-23T16:32:35Z | A UTC (*Z* after time) date and time (`'T%H:%M:%S'`) |
| 2021-09-23T16:32+02:00 | A positive two-hour (+02:00) offset from UTC (e.g., Central European Time) |

Note the importance of being prepared to deal with different time zones. These are not always on lines of longitude (see [Wikipedia’s Time Zone entry](https://en.wikipedia.org/wiki/Time_zone)), and often the best way to derive an accurate time is by using UTC time plus a geographic location.

ISO 8601 is the standard used by JavaScript and is easy to work with in Python. As web data visualizers, our key concern is in creating a string representation that can be passed between Python and JavaScript using JSON and encoded and decoded easily at both ends.

Let’s take a date and time in the shape of a Python `datetime`, convert it into a string, and then see how that string can be consumed by JavaScript.

First we produce our Python `datetime`:

```
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```

This string can then be saved to JSON or CSV, read by JavaScript, and used to create a `Date` object:

```
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

We can return the datetime to ISO 8601 string form with the `toISOString` method:

```
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

Finally, we can read the string back into Python.

If you know that you’re dealing with an ISO-format time string, Python’s `dateutil` module should do the job.^([10](#ch02.xhtml_idm45252314243168)) But you’ll probably want to sanity-check the result:

```
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000,\
tzinfo=tzutc())
```

Note that we’ve lost some resolution in the trip from Python to JavaScript and back again, the latter dealing in milliseconds, not microseconds. This is unlikely to be an issue in any dataviz work but is good to bear in mind just in case some strange temporal errors occur.

# Summary

This chapter aimed to make you comfortable using Python to move data around the various file formats and databases that a data visualizer might expect to bump into. Using databases effectively and efficiently is a skill that takes a while to learn, but you should now be comfortable with basic reading and writing for the large majority of dataviz use cases.

Now that we have the vital lubrication for our dataviz toolchain, let’s get up to scratch on the basic web development skills you’ll need for the chapters ahead.

^([1](#ch02.xhtml_idm45252318985296-marker)) I recommend using JSON over CSV as your preferred data format.

^([2](#ch02.xhtml_idm45252317922176-marker)) The Python module `dateutil` has a parser that will parse most dates and times sensibly, and might be a good basis for this.

^([3](#ch02.xhtml_idm45252317433008-marker)) On a cautionary note, it is probably a bad idea to use different database configurations for testing and production.

^([4](#ch02.xhtml_idm45252317426848-marker)) See details on [SQLAlchemy](http://docs.sqlalchemy.org/en/latest/core/engines.xhtml) of this *lazy initialization*.

^([5](#ch02.xhtml_idm45252317187424-marker)) This assumes the database doesn’t already exist. If it does, `Base` will be used to create new insertions and to interpret retrievals.

^([6](#ch02.xhtml_idm45252315846432-marker)) Dataset’s official motto is “databases for lazy people.” It is not part of the standard Anaconda package, so you’ll want to install it using pip from the command line: `$ pip install dataset`.

^([7](#ch02.xhtml_idm45252315519280-marker)) See [this documentation](https://dataset.readthedocs.org/en/latest/quickstart.xhtml#using-transactions) for further details of how to use transactions to group updates.

^([8](#ch02.xhtml_idm45252314939280-marker)) One of the cool things about MongoDB is that the `ObjectId`s are generated on the client side, removing the need to quiz the database for them.

^([9](#ch02.xhtml_idm45252314370224-marker)) To get the actual local time from UTC, you can store a time zone offset or, better still, derive it from a geocoordinate; this is because time zones do not follow lines of longitude very exactly.

^([10](#ch02.xhtml_idm45252314243168-marker)) To install, just run `pip install python-dateutil`. `dateutil` is a pretty powerful extension of Python’s `datetime`; check it out on [Read the Docs](https://dateutil.readthedocs.org/en/latest/).

# Chapter 3\. Webdev 101

This chapter introduces the core web-development knowledge you will need to understand the web pages you scrape for data and to structure those you want to deliver as the skeleton of your JavaScripted visualizations. As you’ll see, a little knowledge goes a long way in modern webdev, particularly when your focus is building self-contained visualizations and not entire websites (see [“Single-Page Apps”](#ch03.xhtml_spas) for more details).

The usual caveats apply: this chapter is part reference, part tutorial. There will probably be stuff here you know already, so feel free to skip over it and get to the new material.

# The Big Picture

The humble web page, the basic building block of the World Wide Web (WWW)—that fraction of the Internet consumed by humans—is constructed from files of various types. Apart from the multimedia files (images, videos, sound, etc.), the key elements are textual, consisting of Hypertext Markup Language (HTML), Cascading Style Sheets (CSS), and JavaScript. These three, along with any necessary data files, are delivered using the Hypertext Transfer Protocol (HTTP) and used to build the page you see and interact with in your browser window, which is described by the Document Object Model (DOM), a hierarchical tree off which your content hangs. A basic understanding of how these elements interact is vital to building modern web visualizations, and the aim of this chapter is to get you quickly up to speed.

Web development is a big field, and the aim here is not to turn you into a full-fledged web developer. I assume you want to limit the amount of webdev you have to do as much as possible, focusing only on that fraction necessary to build a modern visualization. In order to build the sort of visualizations showcased at [d3js.org](http://d3js.org/), published in the *New York Times*, or incorporated in basic interactive data dashboards, you actually need surprisingly little webdev fu. The result of your labors should be easy to add to a larger website by someone dedicated to that job. In the case of small, personal websites, it’s easy enough to incorporate the visualization yourself.

# Single-Page Apps

*Single-page applications* (SPAs) are web applications (or whole sites) that are dynamically assembled using JavaScript, often building upon a lightweight HTML backbone and CSS styles that can be applied dynamically using class and id attributes. Many modern data visualizations fit this description, including the Nobel Prize visualization this book builds toward.

Often self-contained, the SPA’s root folder can be easily incorporated in an existing website or stand alone, requiring only an HTTP server such as Apache or Nginx.

Thinking of our data visualizations in terms of SPAs removes a lot of the cognitive overhead from the webdev aspect of JavaScript visualizations, allowing us to focus on programming challenges. The skills required to put the visualization on the Web are still fairly basic and quickly amortized. Often it will be someone else’s job.

# Tooling Up

As you’ll see, the webdev needed to make modern data visualizations requires no more than a decent text editor, modern browser, and a terminal ([Figure 3-1](#ch03.xhtml_webdev101_tools)). I’ll cover what I see as the minimal requirements for a webdev-ready editor and nonessential but nice-to-have features.

![dvpj 0401](assets/dvpj_0401.png)

###### Figure 3-1\. Primary webdev tools

My browser development tools of choice are [Chrome’s web-developer kit](https://developers.google.com/web/tools/chrome-devtools/), freely available on all platforms. It has a lot of tab-delineated functionality, the following of which I’ll cover in this chapter:

*   The *Elements* tab, which allows you to explore the structure of a web page, its HTML content, CSS styles, and DOM presentation

*   The *Sources* tab, where most of your JavaScript debugging will take place

You’ll need a terminal for output, starting your local web server, and maybe sketching ideas with the IPython interpreter. These days I tend to use browser-based [Jupyter notebooks](https://jupyter.org/) as my Python dataviz *sketchpad* - one of the key advantages being that the session persists in the form of a notebook (`.ipynb`) file, which you can use to restart the session at later dates. You also get to iteratively explore your data with embedded charts. We’ll be putting this to good use in [Link to Come].

Before dealing with what you do need, let’s deal with a few things you don’t need when setting out, laying a couple of myths to rest on the way.

## The Myth of IDEs, Frameworks, and Tools

There is a common assumption among the prospective JavaScripter that to program for the Web requires a complex toolset, primarily an Intelligent Development Environment (IDE), as used by enterprise—and other—coders everywhere. This is potentially expensive and presents another learning curve. The good news is that you can create professional level web dataviz with nothing more than a decent text-editor. In fact, until you start dealing with modern JavaScript frameworks (and I would hold off on that while you get your webdev legs) an IDE doesn’t provide much advantage, while usually being less performant. More good news is that the free as in beer lightweight [Visual Studio Code IDE (VSCode)](https://code.visualstudio.com/) has become the defacto standard for web-develoment. If you already use VSCode or want a few more bells and whistles, it’s a good workhorse for following this book.

There is also a common myth that one cannot be productive in JavaScript without using a framework of some kind^([1](#ch03.xhtml_idm45252314091216)). At the moment, a number of these frameworks are vying for control of the JS ecosystem, most sponsored by the various huge companies that created them. These frameworks come and go at a dizzying rate, and my advice for anyone starting out in JavaScript is to ignore them entirely while you develop your core skills. Use small, targeted libraries, such as those in the jQuery ecosystem or Underscore’s functional programming extensions, and see how far you can get before needing a *my way or the highway* framework. Only lock yourself into a framework to meet a clear and present need, not because the current JS groupthink is raving about how great it is.^([2](#ch03.xhtml_idm45252314088720)) Another important consideration is that D3, the prime web dataviz library, doesn’t really play well with any of the bigger frameworks I know, particularly the ones that want control over the DOM. Makng D3 framework compliant is an advanced skill.

Another thing you’ll find if you hang around webdev forums, Reddit lists, and Stack Overflow is a huge range of tools constantly clamoring for attention. There are JS+CSS minifiers, watchers to automatically detect file changes and reload web pages during development, among others. While a few of these have their place, in my experience there are a lot of flaky tools that probably cost more time in hair-tearing than they gain in productivity. To reiterate, you can be very productive without these things and should only reach for one to scratch an urgent itch. Some are keepers, but very few are even remotely essential for data visualization work.

## A Text-Editing Workhorse

First and foremost among your webdev tools is a text editor that you are comfortable with and which can, at the very least, do syntax highlighting for multiple languages—in our case, HTML, CSS, JavaScript, and Python. You can get away with a plain, nonhighlighting editor, but in the long run it will prove to be a pain. Things like syntax highlighting, code linting, intelligent indentation, and the like remove a huge cognitive load from the process of programming, so much so that I see their absence as a limiting factor. These are my minimal requirements for a text editor:

*   Syntax highlighting for all languages you use

*   Configurable indentation levels and types for languages (e.g., Python 4 soft tabs, JavaScript 2 soft tabs)

*   Multiple windows/panes/tabs to allow easy navigation around your code base

*   A decent [code linter](https://en.wikipedia.org/wiki/Lint_%28software%29) (see [Figure 3-2](#ch03.xhtml_webdev101_linter))

If you are using a relatively advanced text editor, all the above should come as standard with the exception of code linting, which may require a bit of configuration.

![dvpj 0402](assets/dvpj_0402.png)

###### Figure 3-2\. A running code linter analyzes the JavaScript continuously, highlighting syntax errors in red and adding a ! to the left of the offending line

## Browser with Development Tools

One of the reasons a full-fledged IDE is less vital in modern webdev is that the best place to do debugging is in the web browser itself, and such is the pace of change there that any IDE attempting to emulate that context will have its work cut out for it. On top of this, modern web browsers have evolved a powerful set of debugging and development tools. The best among these is [Chrome Developer Tools](https://developer.chrome.com/docs/devtools/), which offers a huge amount of functionality, from sophisticated (certainly to a Pythonista) debugging (parametric breakpoints, variable watches, etc.) to memory and processor optimization profiling, device emulation (want to know what your web page looks like on a smartphone or tablet?), and a whole lot more. Chrome Developer is my debugger of choice and will be used in this book. Like everything covered, it’s free to use.

## Terminal or Command Prompt

The terminal or command line is where you initiate the various servers and probably output useful logging information. It’s also where you’ll try out Python modules or run a Python interpreter (*IPython* being in many ways the best).

# Building a Web Page

There are four elements to a typical web visualization:

*   An HTML skeleton, with placeholders for our programmatic visualization

*   Cascading Style Sheets (CSS), which define the look and feel (e.g., border widths, colors, font sizes, placement of content blocks).

*   JavaScript to build the visualization

*   Data to be transformed

The first three of these are just text files, created using our favorite editor and delivered to the browser by the web server (see [Link to Come]). Let’s examine each in turn.

## Serving Pages with HTTP

The delivery of the HTML, CSS, and JS files that are used to make a particular web page (and any related data files, multimedia, etc.) is negotiated between a server and browser using the Hypertext Transfer Protocol. HTTP provides a number of methods, the most commonly used being GET, which requests a web resource, retrieving data from the server if all goes well or throwing an error if it doesn’t. We’ll be using GET, along with Python’s requests module, to scrape some web page content in [Chapter 5](#ch05.xhtml_chapter_heavy_scraping).

To negotiate the browser-generated HTTP requests, you’ll need a server. In development, you can run a little server locally using Python’s built-in web-server (one of the batteries included), part of the `http` module. You start the server at the command-line, with an optional port number (default 8000), like this:

```
$ python -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

This server is now serving content locally on port 8080\. You can access the site it is serving by going to the URL *[*http://localhost:8080*](http://localhost:8080)* in your browser.

The `http.server` module is a nice thing to have and OK for demos and the like, but it lacks a lot of basic functionality. For this reason, as we’ll see in [Link to Come], it’s better to master the use of a proper development (and production) server like Flask (this book’s server of choice).

## The DOM

The HTML files you send through HTTP are converted at the browser end into a Document Object Model, or DOM, which can in turn be adapted by JavaScript because this programmatic DOM is the basis of dataviz libraries like D3\. The DOM is a tree structure, represented by hierarchical nodes, the top node being the main web page or document.

Essentially, the HTML you write or generate with a template is converted by the browser into a tree hierarchy of nodes, each one representing an HTML element. The top node is called the *Document Object* and all other nodes descend in a parent-child fashion. Programmatically manipulating the DOM is at the heart of such libraries as jQuery and the mighty D3, so it’s vital to have a good mental model of what’s going on. A great way to get the feel for the DOM is to use a web tool such as *Chrome Developer* (my recommended toolset) to inspect branches of the tree.

Whatever you see rendered on the web page, the bookkeeping of the object’s state (displayed or hidden, matrix transform, etc.) is being done with the DOM. D3’s powerful innovation was to attach data directly to the DOM and use it to drive visual changes (Data-Driven Documents).

## The HTML Skeleton

A typical web visualization uses an HTML skeleton, and builds the visualization on top of it using JavaScript.

HTML is the language used to describe the content of a web page. It was first proposed by physicist Tim Berners-Lee in 1980 while he was working at the CERN particle accelerator complex in Switzerland. It uses tags such as `<div>`, `<img>`, and `<h>` to structure the content of the page, while CSS is used to define the look and feel.^([3](#ch03.xhtml_idm45252314050704)) The advent of HTML5 has reduced the boilerplate considerably, but the essence has remained essentially unchanged over those thirty years.

Fully specced HTML used to involve a lot of rather confusing header tags, but with HTML5 some thought was put into a more user-friendly minimalism. This is pretty much the minimal requirement for a starting template:^([4](#ch03.xhtml_idm45252314048880))

```
<!DOCTYPE html>
<meta charset="utf-8">
<body>
    <!-- page content -->
</body>
```

So we need only declare the document HTML, our character-set 8-bit Unicode, and a `<body>` tag below which to add our page content. This is a big improvement on the bookkeeping required before and provides a very low threshold to entry as far as creating the documents that will be turned into web pages goes. Note the comment tag form: `<!-- comment -->`.

More realistically, we would probably want to add some CSS and JavaScript. You can add both directly to an HTML document by using the `<style>` and `<script>` tags like this:

```
<!DOCTYPE html>
<meta charset="utf-8">
<style>
/* CSS */
</style>
<body>
    <!-- page content -->
    <script>
    // JavaScript...
    </script>
</body>
```

This single-page HTML form is often used in examples such as the visualizations at d3js.org. It’s convenient to have a single page to deal with when demonstrating code or keeping track of files, but generally I’d suggest separating the HTML, CSS, and JavaScript elements into separate files. The big win here, apart from easier navigation as the code base gets larger, is that you can take full advantage of your editor’s specific language enhancements such as solid syntax highlighting and code linting (essentially syntax checking on the fly). While some editors and libraries claim to deal with embedded CSS and JavaScript, I haven’t found an adequate one.

To use CSS and JavaScript files, we just include them in the HTML using `<link>` and `<script>` tags like this:

```
<!DOCTYPE html>
<meta charset="utf-8">
<link rel="stylesheet" href="style.css" />
<body>
    <!-- page content -->
    <script type="text/javascript" src="script.js"></script>
</body>
```

## Marking Up Content

Visualizations often use a small subset of the available HTML tags, usually building the page programmatically by attaching elements to the DOM tree.

The most common tag is the `<div>`, marking a block of content. `<div>`s can contain other `<div>`s, allowing for a tree hierarchy, the branches of which are used during element selection and to propagate user interface (UI) events such as mouse clicks. Here’s a simple `<div>` hierarchy:

```
<div id="my-chart-wrapper" class="chart-holder dev">
    <div id="my-chart" class="bar chart">
         this is a placeholder, with parent #my-chart-wrapper
    </div>
</div>
```

Note the use of `id` and `class` attributes. These are used when you’re selecting DOM elements and to apply CSS styles. IDs are unique identifiers; each element should have only one and there should be only one occurrence of any particular id per page. The class can be applied to multiple elements, allowing bulk selection, and each element can have multiple classes.

For textual content, the main tags are `<p>`, `<h*>`, and `<br>`. You’ll be using these a lot. This code produces [Figure 3-3](#ch03.xhtml_webdev101_h2):

```
<h2>A Level-2 Header</h2>
<p>A paragraph of body text with a line break here..</br>
and a second paragraph...</p>
```

![dvpj 0403](assets/dvpj_0403.png)

###### Figure 3-3\. An h2 header and text

Header tags are reverse-ordered by size from the largest `<h1>`.

`<div>`, `<h*>`, and `<p>` are what is known as *block elements*. They normally begin and end with a new line. The other class of tag is *inline elements*, which display without line breaks. Images `<img>`, hyperlinks `<a>`, and table cells `<td>` are among these, which include the `<span>` tag for inline text:

```
<div id="inline-examples">
    <img src="path/to/image.png" id="prettypic"> 
    <p>This is a <a href="link-url">link</a> to
        <span class="url">link-url</span></p> 
</div>
```

[![1](assets/1.png)](#ch03.xhtml_co_webdev_101_CO1-1)

Note that we don’t need a closing tag for images.

[![2](assets/2.png)](#ch03.xhtml_co_webdev_101_CO1-2)

The span and link are continuous in the text.

Other useful tags include lists, ordered `<ol>` and unordered `<ul>`:

```
<div style="display: flex; gap: 50px"> 
  <div>
    <h3>Ordered (ol) list</h3>
    <ol>
      <li>First Item</li>
      <li>Second Item</li>
    </ol>
  </div>
  <div>
    <h3>Unordered (ul) list</h3>
    <ul>
      <li>First Item</li>
      <li>Second Item</li>
    </ul>
  </div>
</div>
```

[![1](assets/1.png)](#ch03.xhtml_co_webdev_101_CO2-1)

Here we apply a CSS style directly (inline) on the `div` tag. See [“Positioning and Sizing Containers with Flex”](#ch03.xhtml_sect_flexboxes) for an introduction to the `flex` display property.

[Figure 3-4](#ch03.xhtml_webdev101_lists) shows the rendered lists.

![dvpj ch04 lists](assets/dvpj_ch04_lists.png)

###### Figure 3-4\. HTML lists

HTML also has a dedicated `<table>` tag, useful if you want to present raw data in your visualization. This HTML produces the header and row in [Figure 3-5](#ch03.xhtml_webdev101_table):

```
 <table id="chart-data">
  <tr> 
    <th>Name</th>
    <th>Category</th>
    <th>Country</th>
  </tr>
  <tr> 
    <td>Albert Einstein</td>
    <td>Physics</td>
    <td>Switzerland</td>
  </tr>
</table>
```

[![1](assets/1.png)](#ch03.xhtml_co_webdev_101_CO3-1)

The header row

[![2](assets/2.png)](#ch03.xhtml_co_webdev_101_CO3-2)

The first row of data

![dvpj 0404](assets/dvpj_0404.png)

###### Figure 3-5\. An HTML table

When you are making web visualizations, the most often used of the tags above are the textual tags, which provide instructions, information boxes, and so on. But the meat of our JavaScript efforts will probably be devoted to building DOM branches rooted on the Scalable Vector Graphics (SVG) `<svg>` and `<canvas>` tags. On most modern browsers, the `<canvas>` tag also supports a 3D *WebGL* context, allowing *OpenGL* visualizations to be embedded in the page.

We’ll deal with SVG, the focus of this book and the format used by the mighty D3 library, in [“Scalable Vector Graphics”](#ch03.xhtml_sect_svg). Now let’s look at how we add style to our content blocks.

## CSS

*CSS*, short for Cascading Style Sheets, is a language for describing the look and feel of a web page. Though you can hardcode style attributes into your HTML, it’s generally considered bad practice.^([5](#ch03.xhtml_idm45252313353888)) It’s much better to label your tag with an `id` or `class` and use that to apply styles in the stylesheet.

The key word in CSS is *cascading*. CSS follows a precedence rule so that in the case of a clash, the latest style overrides earlier ones. This means the order of inclusion for sheets is important. Usually, you want your stylesheet to be loaded last so that you can override both the browser defaults and styles defined by any libraries you are using.

[Figure 3-6](#ch03.xhtml_css) shows how CSS is used to apply styles to the HTML elements. First you select the element using hashes (#) to indicate a unique ID and dots (.) to select members of a class. You then define one or more property/value pairs. Note that the `font-family` property can be a list of fallbacks, in order of preference. Here we want the browser default `font-family` of `serif` (capped strokes) to be replaced with the more modern `sans-serif`, with `Helvetica Neue` as our first choice.

![dvpj 0405](assets/dvpj_0405.png)

###### Figure 3-6\. Styling the page with CSS

Understanding CSS precedence rules is key to successfully applying styles. In a nutshell, the order is:

1.  `!important` after CSS property trumps all.

2.  The more specific the better (i.e., ids override classes).

3.  The order of declaration: last declaration wins, subject to *1* and *2*.

So, for example, say we have a `<span>` of class `alert`:

```
<span class="alert" id="special-alert">
something to be alerted to</span>
```

Putting the following in our *style.css* file will make the alert text red and bold:

```
.alert { font-weight:bold; color:red }
```

If we then add this to the *style.css*, the id color black will override the class color red, while the class `font-weight` remains bold:

```
#special-alert {background: yellow; color:black}
```

To enforce the color red for alerts, we can use the `!important` directive:^([6](#ch03.xhtml_idm45252313279984))

```
.alert { font-weight:bold; color:red !important }
```

If we then add another stylesheet, *style2.css*, after *style.css*:

```
<link rel="stylesheet" href="style.css" type="text/css" />
<link rel="stylesheet" href="style2.css" type="text/css" />
```

with *style2.css* containing the following:

```
.alert { font-weight:normal }
```

then the `font-weight` of the alert will be reverted to `normal` because the new class style was declared last.

## JavaScript

JavaScript is the only browser-based programming language, with an interpreter included in all modern browsers. In order to do anything remotely advanced (and that includes all modern web visualizations), you should have a JavaScript grounding. Other languages that claim to make client-side/browser programming easier, such as Typescript, Coffeescript, and the like, compile to JavaScript, which means debugging either uses (often flaky) mapping files or involves understanding the automated JavaScript. 99% of all web visualization examples, the ones you should aim to be learning from, are in JavaScript, and voguish alternatives have a way of fading with time. In essence, good competence in (if not mastery of) JavaScript is a prerequisite for interesting web visualizations.

The good news for Pythonistas is that JavaScript is actually quite a nice language once you’ve tamed a few of its more awkward quirks.^([7](#ch03.xhtml_idm45252313175520)) As I showed in [Chapter 1](#ch01.xhtml_chapter_language_bridge), JavaScript and Python have a lot in common and it’s usually easy to translate from one to the other.

## Data

The data needed to fuel your web visualization will be provided by the web server as static files (e.g., JSON or CSV files) or dynamically through some kind of web API (e.g., [RESTful APIs](https://en.wikipedia.org/wiki/Representational_state_transfer)), usually retrieving the data server-side from a database. We’ll be covering all these forms in [Link to Come].

Although a lot of data used to be delivered in [XML](https://en.wikipedia.org/wiki/XML) form, modern web visualization is predominantly about JSON and, to a lesser extent, CSV or TSV files.

[JSON](https://en.wikipedia.org/wiki/JSON) (short for JavaScript Object Notation) is the de facto web visualization data standard and I recommend you learn to love it. It obviously plays very nicely with JavaScript, but its structure will also be familiar to Pythonistas. As we saw in [“JSON”](#ch02.xhtml_read_write_json), reading and writing JSON data with Python is a snap. Here’s a little example of some JSON data:

```
{
  "firstName": "Groucho",
  "lastName": "Marx",
  "siblings": ["Harpo", "Chico", "Gummo", "Zeppo"],
  "nationality": "American",
  "yearOfBirth": 1890
}
```

# Chrome’s Developer Tools

The arms race in JavaScript engines in recent years, which has produced huge increases in performance, has been matched by an increasingly sophisticated range of development tools built in to the various browers. Firefox’s Firebug led the pack for a while but [Chrome’s Developer Tools](https://developer.chrome.com/docs/devtools/) have surpassed it, and are adding functionality all the time. There’s now a huge amount you can do with Chrome’s tabbed tools, but here I’ll introduce the two most useful tabs, the HTML+CSS-focused *Elements* and the JavaScript-focused *Sources*. Both of these work in complement to Chrome’s developer console, demonstrated in [“JavaScript”](#ch01.xhtml_bridge_js_interact).

## The Elements Tab

To access the Elements tab, select More Tools→Developer Tools from the righthand options menu or use the Ctrl-Shift-I keyboard shortcut.

[Figure 3-7](#ch03.xhtml_webdev101_elements) shows the Elements tab at work. You can select DOM elements on the page by using the lefthand magnifying glass and see their HTML branch in the left panel. The right panel allows you to see CSS styles applied to the element and look at any event listeners that are attached or DOM properties.

![dvpj 0406](assets/dvpj_0406.png)

###### Figure 3-7\. Chrome Developer Tools Elements tab

One really cool feature of the Elements tab is that you can interactively change element styling for both CSS styles and attributes.^([8](#ch03.xhtml_idm45252313086528)) This is a great way to refine the look and feel of your data visualizations.

Chrome’s Elements tab provides a great way to explore the structure of a page, finding out how the different elements are positioned. This is good way to get your head around positioning content blocks with the `position` and `float` properties. Seeing how the pros apply CSS styles is a really good way to up your game and learn some useful tricks.

## The Sources Tab

The Sources tab allows you to see any JavaScript included in the page. [Figure 3-8](#ch03.xhtml_webdev101_sources) shows the tab at work. In the lefthand panel, you can select a script or an HTML file with embedded `<script>` tagged JavaScript. As shown, you can place a breakpoint in the code, load the page, and, on break, see the call stack and any scoped or global variables. These breakpoints are parametric, so you can set conditions for them to trigger, which is handy if you want to catch and step through a particular configuration. On break, you have the standard to step in, out, and over functions, and so on.

![dvpj 0407](assets/dvpj_0407.png)

###### Figure 3-8\. Chrome Developer Tools Sources tab

The Sources tab is a fantastic resource and greatly reduces the need for console logging^([9](#ch03.xhtml_idm45252313079168)) when trying to debug JavaScript. In fact, where JS debugging was once a major pain point, it is now almost a pleasure.

## Other Tools

There’s a huge amount of functionality in those Chrome Developer Tools tabs and they are being updated almost daily. You can do memory and CPU timelines and profiling, monitor your network downloads, and test out your pages for different form factors. But you’ll spend the large majority of your time as a data visualizer in the Elements and Sources tabs.

# A Basic Page with Placeholders

Now that we have covered the major elements of a web page, let’s put them together. Most web visualizations start off as HTML and CSS skeletons, with placeholder elements ready to be fleshed out with a little JavaScript plus data (see [“Single-Page Apps”](#ch03.xhtml_spas)).

We’ll first need our HTML skeleton, using the code in [Example 3-1](#ch03.xhtml_skel_html). This consists of a tree of `<div>` content blocks defining three chart-elements: a header, main, and sidebar section. We’ll save this file as *index.xhtml*.

##### Example 3-1\. The file index.xhtml, our HTML skeleton

```
<!DOCTYPE html>
<meta charset="utf-8">

<link rel="stylesheet" href="style.css" type="text/css" />

<body>

  <div id="chart-holder" class="dev">
    <div id="header">
      <h2>A Catchy Title Coming Soon...</h2>
      <p>Some body text describing what this visualization is all
      about and why you should care.</p>
    </div>
    <div id="chart-components">
      <div id="main">
        A placeholder for the main chart.
      </div><div id="sidebar">
        <p>Some useful information about the chart,
          probably changing with user interaction.</p>
      </div>
    </div>
  </div>

  <script src="script.js"></script>
</body>
```

Now we have our HTML skeleton, we want to style it using some CSS. This will use the classes and ids of our content blocks to adjust size, position, background color, etc. To apply our CSS, in [Example 3-1](#ch03.xhtml_skel_html) we import a *style.css* file, shown in [Example 3-2](#ch03.xhtml_skel_css).

##### Example 3-2\. The style.css file, providing our CSS styling

```
body {
    background: #ccc;
    font-family: Sans-serif;
}

div.dev { 
    border: solid 1px red;
}

div.dev div {
    border: dashed 1px green;
}

div#chart-holder {
    width: 600px;
    background :white;
    margin: auto;
    font-size :16px;
}

div#chart-components {
    height :400px;
    position :relative; 
}

div#main, div#sidebar {
    position: absolute; 
}

div#main {
    width: 75%;
    height: 100%;
    background: #eee;
}

div#sidebar {
    right: 0; 
    width: 25%;
    height: 100%;
}
```

[![1](assets/1.png)](#ch03.xhtml_co_webdev_101_CO4-1)

This `dev` class is a handy way to see the border of any visual blocks, which is useful for visualization work.

[![2](assets/2.png)](#ch03.xhtml_co_webdev_101_CO4-2)

Makes `chart-components` the relative parent.

[![3](assets/3.png)](#ch03.xhtml_co_webdev_101_CO4-3)

Makes the `main` and `sidebar` positions relative to `chart-components`.

[![4](assets/4.png)](#ch03.xhtml_co_webdev_101_CO4-4)

Positions this block flush with the right wall of `chart-components`.

We use absolute positioning of the main and sidebar chart elements ([Example 3-2](#ch03.xhtml_skel_css)). There are various ways to position the content blocks with CSS, but absolute positioning gives you explicit control over their placement, which is a must if you want to get the look just right.

After specifying the size of the `chart-components` container, the `main` and `sidebar` child elements are sized and positioned using percentages of their parent. This means any changes to the size of `chart-components` will be reflected in its children.

With our HTML and CSS defined, we can examine the skeleton by firing up Python’s single-line HTTP server in the project directory containing the *index.xhtml* and *style.css* files defined in Examples [3-1](#ch03.xhtml_skel_html) and [3-2](#ch03.xhtml_skel_css), like so:

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

[Figure 3-9](#ch03.xhtml_placeholder) shows the resulting page with the Elements tab open, displaying the page’s DOM tree.

The chart’s content blocks are now positioned and sized correctly, ready for JavaScript to add some engaging content.

![dvpj 0408](assets/dvpj_0408.png)

###### Figure 3-9\. Building a basic web page

# Positioning and Sizing Containers with Flex

Historically positioning and sizing content (usually `<div>` containers) with CSS was somewhat of a dark art. It didn’t help that there were a lot of cross-browser incompatibilities and disagreements about what constituted padding or margins. But even allowing for that the CSS properties used seemed pretty ad-hoc. Often achieving what seems to be a perfectly reasonable positioning or sizing ambition turned out to involve arcane CSS knowledge, hidden in the deep recesses of a Stack Overflow thread. One example being centering a `div` in the horizontal and vertical^([10](#ch03.xhtml_idm45252312675744)). With the advent of the CSS flex-box

Flex-boxes aren’t quite one CSS property to rule them all -the absolute positioning demonstrated in the previous section still has its place, particularly with data visualizations- but they are a collection of very powerful properties which, more often than not, represent the simplest, sometimes the only way, to achieve a particular placing/sizing mission. Effects that used to require CSS expertise are now well within the grasp of a relative newbie and the icing on the cake is that flex-boxes play really well with variable screen ratios - the power of the flex. With that in mind let’s see what can be done with the basic set of flex properties.

First we’ll use a little HTML to create a container div with three child divs (boxes). The child boxes will be of class box with a id to enable specific CSS to be applied:

```
<div class="container" id="top-container">
  <div class="box" id="box1">box 1</div>
  <div class="box" id="box2">box 2</div>
  <div class="box" id="box3">box 3</div>
</div>
```

The initial CSS gives the container a red border, width and height (600x400). The boxes are 100px wide and high (80px plus 10px padding) and have a green border. A novel CSS property is the container’s `display: flex`, which establishes a flex display context. The result of this can be seen in [Figure 3-10](#ch03.xhtml_flex-boxes) (display: flex) which shows the boxes presented in a row rather than the default column, where each box occupies its own row.

```
.container {
  display: flex;
  width: 600px;
  height: 400px;
  border: 2px solid red;
}

.box {
  border: 2px solid green;
  font-size: 28px;
  padding: 10px;
  width: 80px;
  height: 80px;
}
```

![dvpj ch04 flexboxes](assets/dvpj_ch04_flexboxes.png)

###### Figure 3-10\. Positioning and sizing with flex-boxes

Flex displays respond to children with the `flex` property by expanding their size to fit the available space. If we make the boxes flexible they respond by expanding to fill the container row. [Figure 3-10](#ch03.xhtml_flex-boxes) (flex-direction: row) shows the result. Note that the flex property overrides the boxes width property, allowing them to expand.

```
.box {
  /* ... */
  flex: 1;
}
```

The `flex-direction` property is `row` by default. By setting it to `column` the boxes are placed in a column and the height property is overridden to allow them to expand to fit the container’s height. [Figure 3-10](#ch03.xhtml_flex-boxes) (direction column) shows the result.

```
.container {
  /* ... */
  flex-direction: column;
}
```

Removing or commenting out the width and height properties from the boxes makes them fully flexible, able to expand in the horizontal and vertical, producing [Figure 3-10](#ch03.xhtml_flex-boxes) (full flex):

```
.box {
  /* ... */
  /* width: 80px;
  height: 80px; */
  flex: 1;
}
```

If you want to reverse the order of the the flex-boxes there’s a `row-reverse` and `column-reverse` `flex-direction`. [Figure 3-10](#ch03.xhtml_flex-boxes) (column reverse) shows the result of reversing the columns.

```
.container {
  /* ... */
  flex-direction: column-reverse;
}
```

The value of the boxes’ `flex` property represents a sizing weight. Initially all the boxes have a weight of 1, which makes them of equal size. If we give the first box a weight of two it will occupy half (2 / (1 + 1 + 2)) the available space in the row or column direction specified. [Figure 3-10](#ch03.xhtml_flex-boxes) (#box1 flex 2) shows the result of increasing box 1’s flex value:

```
#box1 {
  flex: 2;
}
```

If we return the 100px height and width (including padding) constraints to the boxes and remove their flex property we can demonstrate the power of flex display positioning. We’ll also need to remove the flex directive from box-1:

```
.box {
  width: 80px;
  height: 80px;
  /* flex: 1; */
}

#box1 {
  /* flex: 2; */
}
```

With fixed size content flex displays have a number of properties that allow precise placement of the content. This sort of manipulation used to involve all manner of tricky CSS hacks. First let’s distribute the boxes evenly in their container, using row-based spacing. The magic property is `justify-content` with the value `space-between` and [Figure 3-10](#ch03.xhtml_flex-boxes) (space between) shows the result.

```
.container {
  /* ... */
  flex-direction: row;
  justify-content: space-between;
}
```

There is a `space-around` complement to `space-between` which spaces the content by adding equal padding to left and right. [Figure 3-10](#ch03.xhtml_flex-boxes) (space around) shows the result.

```
.container {
  /* ... */
  justify-content: space-around;
}
```

By combining `justify-content` and the `align-items` property we can achieve the holy-grail of CSS positioning, centering the content in the vertical and the horizontal. We’ll add a gap of 20 pixels between the boxes using the flex display’s `gap` property:

```
.container {
  /* ... */
    gap: 20px;
    justify-content: center;
    align-items: center;
}
```

[Figure 3-10](#ch03.xhtml_flex-boxes) (centered with gap) shows our content sitting squarely in the middle of its container.

Another great things about the flex display is that it is fully recursive. Divs can be both have both a display flex property and be flex content. This makes achieving complex content layouts a breeze. Let’s see a little demonstration of nested flex-boxes, to make the point clear.

We’ll first use some HTML to build a nested tree of boxes (including the main container box). We’ll give each box an container an id and class.

```
 <div class="main-container">

    <div class="container" id="top-container">
      <div class="box" id="box1">box 1</div>
      <div class="box" id="box2">box 2</div>
    </div>

    <div class="container" id="middle-container">
      <div class="box" id="box3">box 3</div>
    </div>

    <div class="container" id="bottom-container">
      <div class="box" id="box4">box 4</div>
      <div class="box" id="box5">
        <div class="box" id="box6">box 6</div>
        <div class="box" id="box7">box 7</div>
      </div>
    </div>

  </div>
```

The following CSS gives the main container a height of 800px (it will fill the available width by default), a flex display and a flex-direction of column, making it stack its flex content.

There are three containers to be stacked, which are both flexible and provide a flex display for their content. The boxes have a red border and are fully flexible (no width or height specified). By default all boxes have a flex weight of one.

The middle container has a fixed width box (width 66%) and uses `justify-content: center` to center it.

The bottom container has a flex value of 2, making it twice the height of its siblings. It has two boxes of equal weight, one of which (box 5) contains two boxes which are stacked (`flex-direction: column`). The fairly complex layout (see [Figure 3-11](#ch03.xhtml_flex-boxes-nested)) is achieved with impressively little CSS and is easily adapted by changing a few flex display properties.

```
.main-container {
  height: 800px;
  padding: 10px;
  border: 2px solid green;
  display: flex;
  flex-direction: column;
}

.container {
  flex: 1;
  display: flex;
}

.box {
  flex: 1;
  border: 2px solid red;
  padding: 10px;
  font-size: 30px;
}

#middle-container {
  justify-content: center;
}

#box3 {
  width: 66%;
  flex: initial;
}

#bottom-container {
  flex: 2;
}

#box5 {
  display: flex;
  flex-direction: column;
}
```

![dvpj ch04 flexboxes nested](assets/dvpj_ch04_flexboxes_nested.png)

###### Figure 3-11\. Nested flex-boxes

Flex-boxes provide a very powerful sizing and positioning context for your HTML content which responds to container size and can be easily adapted. If you want your content in a column rather than row then a single property change makes it so.For more precise positioning and sizing control there is the [CSS grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout) but I would recommend focusing your initial energies on the flex display - it represents the best return on your learning investment in CSS right now. For further examples [here’s](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) a good article on flex-boxes and [here’s](https://flexboxsheet.com/) a handy cheatsheet.

## Filling the Placeholders with Content

With our content blocks defined in HTML and positioned with CSS, a modern data visualization uses JavaScript to construct its interactive charts, menus, tables, and the like. There are many ways to create visual content (aside from image or multimedia tags) in your modern browser, the main ones being:

*   Scalable Vector Graphics (SVG) using special HTML tags

*   Drawing to a 2D `canvas` context

*   Drawing to a 3D `canvas` WebGL context, allowing a subset of OpenGL commands

*   Using modern CSS to create animations, graphic primitives, and more.

Because SVG is the language of choice for D3, in many ways the biggest JavaScript dataviz library, many of the cool web data visualizations you have seen, such as those by the *New York Times*, are built using it. Broadly speaking, unless you anticipate having lots (>1,000) of moving elements in your visualization or need to use a specific `canvas`-based library, SVG is probably the way to go.

By using vectors instead of pixels to express its primitives, SVG will generally produce cleaner graphics that respond smoothly to scaling operations. It’s also much better at handling text, a crucial consideration for many visualizations. Another key advantage of SVG is that user interaction (e.g., mouse hovering or clicking) is native to the browser, being part of the standard DOM event handling.^([11](#ch03.xhtml_idm45252311823664)) A final point in its favor is that because the graphic components are built on the DOM, you can inspect and adapt them using your browser’s development tools (see [“Chrome’s Developer Tools”](#ch03.xhtml_chrome_tab)). This can make debugging and refining your visualizations much easier than trying to find errors in the `canvas`’s relatively black box.

`canvas` graphics contexts come into their own when you need to move beyond simple graphic primitives like circles and lines, such as when incorporating images like PNGs and JPGs. `canvas` is usually considerably more performant than SVG, so anything with lots of moving elements^([12](#ch03.xhtml_idm45252311818880)) is better off rendered to a canvas. If you want to be really ambitious or move beyond 2D graphics, you can even unleash the awesome power of modern graphics cards by using a special form of canvas context, the OpenGL-based WebGL context. Just bear in mind that what would be simple user interaction with SVG (e.g., clicking on a visual element) often has to be derived from mouse coordinates manually, which adds a tricky layer of complexity.

The Nobel Prize data visualization realized at the end of this book’s toolchain is built primarily with D3, so SVG graphics are the focus of this book. Being comfortable with SVG is fundamental to modern web-based dataviz, so let’s take a little primer.

# Scalable Vector Graphics

All SVG creations start with an `<svg>` root tag. All graphical elements, such as circles and lines, and groups thereof, are defined on this branch of the DOM tree. [Example 3-3](#ch03.xhtml_webdev_svg_tag) shows a little SVG context we’ll use in upcoming demonstrations, a light-gray rectangle with id `chart`. We also include the D3 library, loaded from d3js.org and a *script.js* JavaScript file in the project folder.

##### Example 3-3\. A basic SVG context

```
<!DOCTYPE html>
<meta charset="utf-8">
<!-- A few CSS style rules -->
<style>
  svg#chart {
  background: lightgray;
  }
</style>

<svg id="chart" width="300" height="225">
</svg>

<!-- Third-party libraries and our JS script. -->
<script src="http://d3js.org/d3.v7.min.js"></script>
<script src="script.js"></script>
```

Now that we’ve got our little SVG canvas in place, let’s start doing some drawing.

## The <g> Element

We can group shapes within our `<svg>` element by using the group `<g>` element. As we’ll see in [“Working with Groups”](#ch03.xhtml_sect_groups), shapes contained in a group can be manipulated together, including changing their position, scale, or opacity.

## Circles

Creating SVG visualizations, from the humblest little static bar chart to full-fledged interactive, geographic masterpieces, involves putting together elements from a fairly small set of graphical primitives such as lines, circles, and the very powerful paths. Each of these elements will have its own DOM tag, which will update as it changes.^([13](#ch03.xhtml_idm45252311767408)) For example, its *x* and *y* attributes will change to reflect any translations within its `<svg>` or group (`<g>`) context.

Let’s add a circle to our `<svg>` context to demonstrate:

```
<svg id="chart" width="300" height="225">
  <circle r="15" cx="100" cy="50"></circle>
</svg>
```

With a little CSS to provide the circle’s fill color:

```
#chart circle{ fill: lightblue }
```

This produces [Figure 3-12](#ch03.xhtml_svg_circle). Note that the *y* coordinate is measured from the top of the `<svg>` `'#chart'` container, a common graphic convention.

![dvpj 0409](assets/dvpj_0409.png)

###### Figure 3-12\. An SVG circle

Now let’s see how we go about applying styles to SVG elements.

## Applying CSS Styles

The circle in [Figure 3-12](#ch03.xhtml_svg_circle) is fill-colored light blue using CSS styling rules:

```
#chart circle{ fill: lightblue }
```

In modern browsers, you can set most visual SVG styles using CSS, including `fill`, `stroke`, `stroke-width`, and `opacity`. So if we wanted a thick, semi-transparent green line (with id `total`) we could use the following CSS:

```
#chart line#total {
    stroke: green;
    stroke-width: 3px;
    opacity: 0.5;
}
```

You can also set the styles as attributes of the tags, though CSS is generally preferable.

```
<svg>
  <circle r="15" cx="100" cy="50" fill="lightblue"></circle>
</svg>
```

###### Tip

Which SVG features can be set by CSS and which can’t is a source of some confusion and plenty of gotchas. The SVG spec distinguishes between element [properties](http://bit.ly/28RR1Ne) and attributes, the former being more likely to be found among the valid CSS styles. You can investigate the valid CSS properties using Chrome’s Elements tab and its autocomplete. Also, be prepared for some surprises. For example, SVG text is colored by the `fill`, not `color`, property.

For `fill` and `stroke`, there are various color conventions you can use:

*   Named HTML colors, such as lightblue

*   Using HTML hex codes (#RRGGBB); for example, white is #FFFFFF

*   RGB values; for example, red = rgb(255, 0, 0)

*   RGBA values, where A is an alpha channel (0–1); for example, half-transparent blue is rgba(0, 0, 255, 0.5)

In addition to adjusting the color’s alpha channel with RGBA, you can fade the SVG elements using their `opacity` property. Opacity is used a lot in D3 animations.

Stroke width is measured in pixels by default but can use points.

## Lines, Rectangles, and Polygons

We’ll add a few more elements to our chart to produce [Figure 3-13](#ch03.xhtml_svg_axes).

![dvpj 0410](assets/dvpj_0410.png)

###### Figure 3-13\. Adding a few elements to our dummy chart

First we’ll add a couple of simple axis lines to our chart, using the `<line>` tag. Line positions are defined by a start coordinate (x1, y1) and an end one (x2, y2):

```
<svg>
  <line x1="20" y1="20" x2="20" y2="130"></line>
  <line x1="20" y1="130" x2="280" y2="130"></line>
</svg>
```

We’ll also add a dummy legend box in the top-right corner using an SVG rectangle. Rectangles are defined by *x* and *y* coordinates relative to their parent container, and a width and height:

```
<svg>
  <rect x="240" y="5" width="55" height="30"></rect>
</svg>
```

You can create irregular polygons using the `<polygon>` tag, which takes a list of coordinate pairs. Let’s make a triangle marker in the bottom right of our chart:

```
<svg>
  <polygon points="210,100, 230,100, 220,80"></polygon>
</svg>
```

We’ll style the elements with a little CSS:

```
#chart circle {fill: lightblue}
#chart line {stroke: #555555; stroke-width: 2}
#chart rect {stroke: red; fill: white}
#chart polygon {fill: green}
```

Now that we’ve got a few graphical primitives in place, let’s see how we add some text to our dummy chart.

## Text

One of the key strengths of SVG over the rasterized `canvas` context is how it handles text. Vector-based text tends to look a lot clearer than its pixelated counterparts and benefits from smooth scaling, too. You can also adjust stroke and fill properties, just like any SVG element.

Let’s add a bit of text to our dummy chart: a title and labeled y-axis (see [Figure 3-14](#ch03.xhtml_svg_text)).

We place text using *x* and *y* coordinates. One important property is the `text-anchor`, which stipulates where the text is placed relative to its x position. The options are `start`, `middle`, and `end`; `start` is the default.

We can use the `text-anchor` property to center our chart title. We set the *x* coordinates at half the chart width and then set the `text-anchor` to `middle`:

```
<svg>
  <text id="title" text-anchor="middle" x="150" y="20">
    A Dummy Chart
  </text>
</svg>
```

As with all SVG primitives, we can apply scaling and rotation transforms to our text. To label our y-axis, we’ll need to rotate the text to the vertical ([Example 3-4](#ch03.xhtml_svg_text_rotate)). By convention, rotations are clockwise by degree so we’ll want a counterclockwise, –90 degree rotation. By default rotations are around the (0,0) point of the element’s container (`<svg>` or group `<g>`). We want to rotate our text around its own position, so first translate the rotation point using the extra arguments to the `rotate` function. We also want to first set the `text-anchor` to the end of the `y axis label` string to rotate about its end point.

##### Example 3-4\. Rotating text

```
<svg>
  <text x="20" y="20" transform="rotate(-90,20,20)"
      text-anchor="end" dy="0.71em">y axis label</text>
</svg>
```

In [Example 3-4](#ch03.xhtml_svg_text_rotate), we make use of the text’s `dy` attribute, which, along with `dx`, can be used to make fine adjustments to the text’s position. In this case, we want to lower it so that when rotated counterclockwise it will be to the right of the y-axis.

SVG text elements can also be styled with CSS. Here we set the `font-family` of the chart to `sans-serif` and the `font-size` to `16px`, using the `title` id to make that a little bigger:

```
#chart {
background: #eee;
font-family: sans-serif;
}
#chart text{ font-size: 16px }
#chart text#title{ font-size: 18px }
```

![dvpj 0411](assets/dvpj_0411.png)

###### Figure 3-14\. Some SVG text

Note that the `text` elements inherit `font-family` and `font-size` from the chart’s CSS; you don’t have to specify a `text` element.

## Paths

Paths are the most complicated and powerful SVG element, enabling the creation of multiline, multicurve component paths that can be closed and filled, creating pretty much any shape you want. A simple example is adding a little chart line to our dummy chart to produce [Figure 3-15](#ch03.xhtml_svg_path).

![dvpj 0412](assets/dvpj_0412.png)

###### Figure 3-15\. A red line path from the chart axis

The red path in [Figure 3-15](#ch03.xhtml_svg_path) is produced by the following SVG:

```
<svg>
  <path d="M20 130L60 70L110 100L160 45"></path>
</svg>
```

The `path`’s `d` attribute specifies the series of operations needed to make the red line. Let’s break it down:

*   “M20 130”: move to coordinate (20, 130)

*   “L60 70”: draw a line to (60, 70)

*   “L110 100”: draw a line to (110, 100)

*   “L160 45”: draw a line to (160, 45)

You can imagine `d` as a set of instructions to a pen to move to a point with `M` raising the pen from the canvas.

A little CSS styling is needed. Note that the `fill` is set to `none`; otherwise, to create a fill area, the path would be closed, drawing a line from its end to beginning points, and any enclosed areas filled in with the default color black:

```
#chart path {stroke: red; fill: none}
```

As well as the `moveto 'M'` and `lineto 'L'`, the path has a number of other commands to draw arcs, Bézier curves, and the like. SVG arcs and curves are commonly used in dataviz work, with many of D3’s libraries making use of them.^([14](#ch03.xhtml_idm45252311029328)) [Figure 3-16](#ch03.xhtml_svg_arc) shows some SVG elliptical arcs created by the following code:

```
<svg id="chart" width="300" height="150">
  <path d="M40 40
           A30 40  
           0 0 1  
           80 80
           A50 50  0 0 1  160  80
           A30 30  0 0 1  190  80
">
</svg>
```

[![1](assets/1.png)](#ch03.xhtml_co_webdev_101_CO5-1)

Having moved to position (40, 40), draw an elliptical arc with x-radius 30, y-radius 40, and end point (80, 80).

[![2](assets/2.png)](#ch03.xhtml_co_webdev_101_CO5-2)

The first flag (0) sets the x axis rotation, in this case the conventional zero. See [here](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs) for a visual demonstration. The last two flags (0, 1) are `large-arc-flag`, specifying which arc of the ellipse to use and `sweep-flag`, which specifies which of the two possible ellipses defined by start and end points to use.

![dvpj 0413](assets/dvpj_0413.png)

###### Figure 3-16\. Some SVG elliptical arcs

The key flags used in the elliptical arc (`large-arc-flag` and `sweep-flag`) are, like most things geometric, better demonstrated than described. [Figure 3-17](#ch03.xhtml_svg_arc_flags) shows the effect of changing the flags for the same relative beginning and end points, like so:

```
<svg id="chart" width="300" height="150">
  <path d="M40 80
           A30 40  0 0 1  80 80
           A30 40  0 0 0  120  80
           A30 40  0 1 0  160  80
           A30 40  0 1 1  200  80
">
</svg>
```

![dvpj 0414](assets/dvpj_0414.png)

###### Figure 3-17\. Changing the elliptic-arc flags

As well as lines and arcs, the `path` element offers a number of Bézier curves, including quadratic, cubic, and compounds of the two. With a little work, these can create any line path you want. There’s a nice run-through [on SitePoint](http://www.sitepoint.com/closer-look-svg-path-data/) with good illustrations.

For the definitive list of `path` elements and their arguments, go [to the w3 source](http://www.w3.org/TR/SVG/paths.xhtml). And for a nice round-up, see [Jakob Jenkov’s introduction](http://tutorials.jenkov.com/svg/path-element.xhtml).

## Scaling and Rotating

As befits their vector nature, all SVG elements can be transformed by geometric operations. The most commonly used are `rotate`, `translate`, and `scale`, but you can also apply skewing using `skewX` and `skewY` or use the powerful, multipurpose *matrix* transform.

Let’s demonstrate the most popular transforms, using a set of identical rectangles. The transformed rectangles in [Figure 3-18](#ch03.xhtml_svg_transform) are achieved like so:

```
<svg id="chart" width="300" height="150">
  <rect width="20" height="40" transform="translate(60, 55)"
        fill="blue"/>
  <rect width="20" height="40" transform="translate(120, 55),
        rotate(45)" fill="blue"/>
  <rect width="20" height="40" transform="translate(180, 55),
        scale(0.5)" fill="blue"/>
  <rect width="20" height="40" transform="translate(240, 55),
        rotate(45),scale(0.5)" fill="blue"/>
</svg>
```

![dvpj 0415](assets/dvpj_0415.png)

###### Figure 3-18\. Some SVG transforms: rotate(45), scale(0.5), scale(0.5), then rotate(45)

###### Note

The order in which transforms are applied is important. A rotation of 45 degrees clockwise folllowed by a translation along the x-axis will see the element moved southeasterly, whereas the reverse operation moves it to the left and then rotates it.

## Working with Groups

Often when you are constructing a visualization, it’s helpful to group the visual elements. A couple of particular uses are:

*   When you require local coordinate schemes (e.g., if you have a text label for an icon and you want to specify its position relative to the icon, not the whole `<svg>` canvas).

*   If you want to apply a scaling and/or rotation transformation to a subset of the visual elements.

SVG has a group `<g>` tag for this, which you can think of as a mini canvas within the `<svg>` canvas. Groups can contain groups, allowing for very flexible geometric mappings.^([15](#ch03.xhtml_idm45252310811056))

[Example 3-5](#ch03.xhtml_svg_group_code) groups shapes in the center of the canvas, producing [Figure 3-19](#ch03.xhtml_svg_group). Note that the position of `circle`, `rect`, and `path` elements is relative to the translated group.

##### Example 3-5\. Grouping SVG shapes

```
<svg id="chart" width="300" height="150">
  <g id="shapes" transform="translate(150,75)">
    <circle cx="50" cy="0" r="25" fill="red" />
    <rect x="30" y="10" width="40" height="20" fill="blue" />
    <path d="M-20 -10L50 -10L10 60Z" fill="green" />
    <circle r="10" fill="yellow">
  </g>
</svg>
```

![dvpj 0416](assets/dvpj_0416.png)

###### Figure 3-19\. Grouping shapes with SVG <g> tag

If we now apply a transform to the group, all shapes within it will be affected. [Figure 3-20](#ch03.xhtml_svg_group_transform) shows the result of scaling [Figure 3-19](#ch03.xhtml_svg_group) by a factor of 0.75 and then rotating it 90 degrees, which we achieve by adapting the transform attribute, like so:

```
<svg id="chart" width="300" height="150">
  <g id="shapes",
     transform = "translate(150,75),scale(0.5),rotate(90)">
     ...
</svg>
```

![dvpj 0417](assets/dvpj_0417.png)

###### Figure 3-20\. Transforming an SVG group

## Layering and Transparency

The order in which the SVG elements are added to the DOM tree is important, with later elements taking precedence, layering over others. In [Figure 3-19](#ch03.xhtml_svg_group), for example, the triangle path obscures the red circle and blue rectangle and is in turn obscured by the yellow circle.

Manipulating the DOM ordering is an important part of JavaScripted dataviz (e.g., D3’s `insert` method allows you to place an SVG element before an existing one).

Element transparency can be manipulated using the alpha channel of `rgba(R,G,B,A)` colors or the more convenient `opacity` property. Both can be set using CSS. For overlaid elements, opacity is cumulative, as demonstrated by the color triangle in [Figure 3-21](#ch03.xhtml_svg_transparency), produced by the following SVG:

```
<style>
  #chart circle { opacity: 0.33 }
</style>

<svg id="chart" width="300" height="150">
  <g transform="translate(150, 75)">
    <circle cx="0" cy="-20" r="30" fill="red"/>
    <circle cx="17.3" cy="10" r="30" fill="green"/>
    <circle cx="-17.3" cy="10" r="30" fill="blue"/>
  </g>
</svg>
```

![dvpj 0418](assets/dvpj_0418.png)

###### Figure 3-21\. Manipulating opacity with SVG

The SVG elements demonstrated here were handcoded in HTML, but in data visualization work they are almost always added programmatically. Thus the basic D3 workflow is to add SVG elements to a visualization, using data files to specify their attributes and properties.

## JavaScripted SVG

The fact that SVG graphics are described by DOM tags has a number of advantages over a black box such as the `<canvas>` context. For example, it allows nonprogrammers to create or adapt graphics and is a boon for debugging.

In web dataviz, pretty much all your SVG elements will be created with JavaScript, through a library such as D3\. You can inspect the results of this scripting using the browser’s Elements tab (see [“Chrome’s Developer Tools”](#ch03.xhtml_chrome_tab)), which is a great way to refine and debug your work (e.g., nailing an annoying visual glitch).

As a little taster for things to come, let’s use D3 to scatter a few red circles on an SVG canvas. The dimensions of the canvas and circles are contained in a `data` object sent to a `chartCircles` function.

We use a little HTML placeholder for the `<svg>` element:

```
<!DOCTYPE html>
<meta charset="utf-8">

<style>
  #chart { background: lightgray; }
  #chart circle {fill: red}
</style>

<body>
  <svg id="chart"></svg>

  <script src="http://d3js.org/d3.v7.min.js"></script>
  <script src="script.js"></script>
</body>
```

With our placeholder SVG `chart` element in place, a little D3 in the *script.js* file is used to turn some data into the scattered circles (see [Figure 3-22](#ch03.xhtml_webdev101_d3_circles)):

```
// script.js

var chartCircles = function(data) {

    var chart = d3.select('#chart');
    // Set the chart height and width from data
    chart.attr('height', data.height).attr('width', data.width);
    // Create some circles using the data
    chart.selectAll('circle').data(data.circles)
        .enter()
        .append('circle')
        .attr('cx', function(d) { return d.x })
        .attr('cy', d => d.y) 
        .attr('r', d => d.r);
};

var data = {
    width: 300, height: 150,
    circles: [
        {'x': 50, 'y': 30, 'r': 20},
        {'x': 70, 'y': 80, 'r': 10},
        {'x': 160, 'y': 60, 'r': 10},
        {'x': 200, 'y': 100, 'r': 5},
    ]
};

chartCircles(data);
```

[![1](assets/1.png)](#ch03.xhtml_co_webdev_101_CO6-1)

This is the modern short-hand arrow-based anonymous function, equivalent to the long form on the line above. D3 makes use of a lot of these for accessing the properties of bound data objects so this new syntax is a big win.

![dvpj 0419](assets/dvpj_0419.png)

###### Figure 3-22\. D3-generated circles

We’ll see exactly how D3 works its magic in [Link to Come]. For now, let’s summarize what we’ve learned in this chapter.

# Summary

This chapter provided a basic set of modern web-development skills for the budding data visualizer. It showed how the various elements of a web page (HTML, CSS stylesheets, JavaScript, and media files) are delivered by HTTP and, on being received by the browser, combined to become the web page the user sees. We saw how content blocks are described, using HTML tags such as `div` and `p`, and then styled and positioned using CSS. We also covered Chrome’s Elements and Sources tabs, which are the key browser development tools. Finally we had a little primer in SVG, the language in which most modern web data visualizations are expressed. These skills will be extended when our toolchain reaches its D3 visualization and new ones will be introduced in context.

^([1](#ch03.xhtml_idm45252314091216-marker)) There are some interesting alternatives to full-blown frameworks currently generating a buzz, such as [Alpine and htmx](https://www.saaspegasus.com/guides/modern-javascript-for-django-developers/htmx-alpine/), which play well with Python web-servers like Django and [Flask](https://testdriven.io/blog/flask-htmx-tailwind/)

^([2](#ch03.xhtml_idm45252314088720-marker)) I bear the scars so you don’t have to.

^([3](#ch03.xhtml_idm45252314050704-marker)) You can code style in HTML tags using the `style` attribute, but it’s generally bad practice. It’s better to use classes and ids defined in CSS.

^([4](#ch03.xhtml_idm45252314048880-marker)) As demonstrated [by Mike Bostock](http://bost.ocks.org/mike/d3/workshop/#8), with a hat-tip to Paul Irish.

^([5](#ch03.xhtml_idm45252313353888-marker)) This is not the same as programmatically setting styles, which is a hugely powerful technique that allows styles to adapt to user interaction.

^([6](#ch03.xhtml_idm45252313279984-marker)) This is generally considered bad practice and is usually an indication of poorly structured CSS. Use with extreme caution, as it can make life very difficult for codevelopers.

^([7](#ch03.xhtml_idm45252313175520-marker)) These are succinctly discussed in Douglas Crockford’s famously short *JavaScript: The Good Parts* (O’Reilly).

^([8](#ch03.xhtml_idm45252313086528-marker)) Being able to play with attributes is particularly useful when trying to get Scalable Vector Graphics (SVG) to work.

^([9](#ch03.xhtml_idm45252313079168-marker)) Logging is a great way of tracking data flow through your app. I recommend you adopt a consistent approach here.

^([10](#ch03.xhtml_idm45252312675744-marker)) [Here’s a thread showing the many and varied *solutions* to the problem, none of which could be called elegant.](https://stackoverflow.com/questions/19461521/how-to-center-an-element-horizontally-and-vertically)

^([11](#ch03.xhtml_idm45252311823664-marker)) With a `canvas` graphic context, you generally have to contrive your own event handling.

^([12](#ch03.xhtml_idm45252311818880-marker)) This number changes with time and the browser in question, but as a rough rule of thumb, SVG often starts to strain in the low thousands.

^([13](#ch03.xhtml_idm45252311767408-marker)) You should be able to use your browser’s development tools to see the tag attributes updating in real time.

^([14](#ch03.xhtml_idm45252311029328-marker)) [Mike Bostock’s chord diagram](http://bl.ocks.org/mbostock/4062006) is a nice example, and uses D3’s `chord` function.

^([15](#ch03.xhtml_idm45252310811056-marker)) For example, a body group can contain an arm group, which can contain a hand group, which can contain finger elements.

# Chapter 4\. Getting Data off the Web with Python

A fundamental part of the data visualizer’s skill set is getting the right dataset in as clean a form as possible. Sometimes you will be given a nice, clean dataset to analyse but often you will be tasked with either finding the data and/or cleaning the data supplied.

And more often than not these days getting data involves getting it off the Web. There are various ways you can do this, and Python provides some great libraries that make sucking up the data easy.

The main ways to get data off the Web are:

*   Get a raw data file in a recognized data format (e.g., JSON or CSV) over HTTP

*   Use a dedicated API to get the data

*   Scrape the data by getting web pages via HTTP and parsing them locally for the required data

This chapter will deal with these ways in turn, but first let’s get acquainted with the best Python HTTP library out there: `requests`.

# Getting Web Data with the requests Library

As we saw in [Chapter 3](#ch03.xhtml_chapter_webdev101), the files that are used by web browsers to construct web pages are communicated via the Hypertext Transfer Protocol (HTTP), first developed by [Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee). Getting web content in order to parse it for data involves making HTTP requests.

Negotiating HTTP requests is a vital part of any general-purpose language, but getting web pages with Python used to be a rather irksome affair. The venerable `urllib2` library was hardly user-friendly, with a very clunky API. [`requests`](http://docs.python-requests.org/en/latest/), courtesy of Kennith Reitz, changed that, making HTTP a relative breeze and fast establishing itself as the go-to Python HTTP library.

`requests` is not part of the Python standard library^([1](#ch04.xhtml_idm45252310284368)) but is part of the [Anaconda package](http://docs.continuum.io/anaconda/pkg-docs) (see [Link to Come]). If you’re not using Anaconda, the following `pip` command should do the job:

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

If you’re using a Python version prior to 2.7.9 (I strongly recommend using Python 3+ whereever possible), then using `requests` may generate some [Secure Sockets Layer (SSL)](https://en.wikipedia.org/wiki/SSL) warnings. Upgrading to newer SSL libraries should fix this:^([2](#ch04.xhtml_idm45252310034512))

```
$ pip install --upgrade ndg-httpsclient
```

Now that you have `requests` installed, you’re ready to perform the first task mentioned at the beginning of this chapter and grab some raw data files off the Web.

# Getting Data Files with requests

A Python interpreter session is a good way to put `requests` through its paces, so find a friendly local command line, fire up IPython, and import `requests`:

```
$ ipython
Python 3.8.9 (default, Apr  3 2021, 01:02:10)
...

In [1]: import requests
```

To demonstrate, let’s use the library to download a Wikipedia page. We use the `requests` library’s `get` method to get the page and, by convention, assign the result to a `response` object.

```
response = requests.get(\
"https://en.wikipedia.org/wiki/Nobel_Prize")
```

Let’s use Python’s [`dir`](https://docs.python.org/3/library/functions.xhtml#dir) method to get a list of the `response` object’s attributes:

```
dir(response)
Out:
...
 'content',
 'cookies',
 'elapsed',
 'encoding',
 'headers',
 ...
 'iter_content',
 'iter_lines',
 'json',
 'links',
 ...
 'status_code',
 'text',
 'url']
```

Most of these attributes are self-explanatory and together provide a lot of information about the HTTP response generated. You’ll use a small subset of these attributes generally. Firstly, let’s check the status of the response:

```
response.status_code
Out: 200
```

As all good minimal web developers know, 200 is the [HTTP status code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) for OK, indicating a successful transaction. Other than 200, the most common codes are:

401 (Unauthorized)

Attempting unauthorized access

400 (Bad Request)

Trying to access the web server incorrectly

403 (Forbidden)

Similar to 401 but no login opportunity was available

404 (Not Found)

Trying to access a web page that doesn’t exist

500 (Internal Server Error)

A general-purpose, catch-all error

So, for example, if we made a spelling mistake with our request, asking to see the `SNoble_Prize` page, we’d get a 404 (Not Found) error:

```
not_found_response = requests.get(\
"http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

With our 200 OK response, from the correctly spelled request, let’s look at some of the info returned. A quick overview can be had with the `headers` property:

```
response.headers
Out: {
  'Date': 'Sat, 23 Oct 2021 23:58:49 GMT',
  'Server': 'mw1435.eqiad.wmnet',
  'Content-Length': '87144', ...
  'Content-Encoding': 'gzip', ...
  'Last-Modified': 'Sat, 23 Oct 2021 17:14:09 GMT', ...
  'Date': 'Mon, 23 Nov 2015 21:33:52 GMT',
  'Content-Type': 'text/html; charset=UTF-8'...
  }
```

This shows, among other things, that the page returned was gzip-encoded and 87 KB in size with `Content-Type` of `text/html`, encoded with Unicode UTF-8.

Since we know text has been returned, we can use the `text` property of the response to see what it is:

```
response.text
Out: u'<!DOCTYPE html>\n<html lang="en"
dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
/>\n<title>Nobel Prize - Wikipedia, the free
encyclopedia</title>\n<script>document.documentElement... =
```

This shows that we do indeed have our Wikipedia HTML page, with some inline JavaScript. As we’ll see in [“Scraping Data”](#ch04.xhtml_get_data_scraping), in order to make sense of this content, we’ll need a parser to read the HTML and provide the content blocks.

`requests` can be a convenient way of getting web data into your program or Python session. For example, we can grab one of the datasets from the huge [US government catalog](https://data.gov), which often has the choice of various file formats (e.g., JSON or CSV). Picking randomly, here’s the data from a 2006–2010 study on food affordability, in JSON format. Note that we check that it has been fetched correctly, with a `status_code` of `200`:

```
response = requests.get(
"https://chhs.data.ca.gov/api/views/pbxw-hhq8/rows.json?\
accessType=DOWNLOAD")

response.status_code
Out: 200
```

###### Warning

Unfortunately, access to datasets from *data.gov* is a little unreliable. If the example dataset shown is not available, I recommend choosing another and making sure you can access its data using requests.

For JSON data, `requests` has a convenience method, allowing us to access the response data as a Python dictionary. This contains meta-data and a list of data items:

```
data = response.json()
data.keys()
Out:
[u'meta', u'data']

data['meta']['view']['description']
Out: u'This table contains data on the average cost of a
market basket of nutritious food items relative to income for
female-headed households with children, for California, its
regions, counties, and cities/towns.  The ratio uses data from
the U.S. Department of Agriculture...

data['data'][0]
Out:
[1,
 u'4303993D-76F7-4A5C-914E-FDEA4EAB67BA',
 ...
 u'Food affordability for female-headed household with
 children under 18 years',
 u'2006-2010',
 u'1',
 u'AIAN',
 u'CA',
 u'06',
 u'California', ...
```

Now that we’ve grabbed a raw page and a JSON file off the Web, let’s see how to use `requests` to consume a web data API.

# Using Python to Consume Data from a Web API

If the data file you need isn’t on the Web, there may well be an Application Programming Interface (API) serving the data you need. Using this will involve making a request to the appropriate server to retrieve your data in a fixed format or one you get to specify in the request.

The most popular data formats for web APIs are JSON and XML, though a number of esoteric formats exist. For the purposes of the JavaScripting data visualizer, JavaScript Object Notation (JSON) is obviously preferred (see [“Data”](#ch03.xhtml_sect_data)). Lucky for us, it is also starting to predominate.

There are different approaches to creating a web API, and for a few years there was a little war of the architectures among the three main types of APIs inhabiting the Web:

[REST](https://en.wikipedia.org/wiki/Representational_state_transfer)

Short for REpresentational State Transfer, using a combination of HTTP verbs (GET, POST, etc.) and Uniform Resource Identifiers (URIs; e.g., */user/kyran*) to access, create, and adapt data.

[XML-RPC](https://en.wikipedia.org/wiki/XML-RPC)

A remote procedure call (RPC) protocol using XML encoding and HTTP transport.

[SOAP](https://en.wikipedia.org/wiki/SOAP)

Short for Simple Object Access Protocol, using XML and HTTP.

This battle seems to be resolving in a victory for [RESTful APIs](http://en.wikipedia.org/wiki/Representational_state_transfer), and this is a very good thing. Quite apart from RESTful APIs being more elegant, and easier to use and implement (see [Link to Come]), some standardization here makes it much more likely that you will recognize and quickly adapt to a new API that comes your way. Ideally, you will be able to reuse existing code.

Most access and manipulation of remote data can be summed up by the acronym CRUD (create, retrieve, update, delete), originally coined to describe all the major functions implemented in relational databases. HTTP provides CRUD counterparts with the POST, GET, PUT, and DELETE verbs and the REST abstraction builds on this use of these verbs, acting on a [Universal Resource Identifier (URI)](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier).

Discussions about what is and isn’t a proper RESTful interface can get quite involved, but essentially the URI (e.g., *[*http://example.com/api/items/2*](http://example.com/api/items/2)*) should contain all the information required in order to perform a CRUD operation. The particular operation (e.g., GET or DELETE) is specified by the HTTP verb. This excludes architectures such as SOAP, which place stateful information in metadata on the requests header. Imagine the URI as the virtual address of the data and CRUD all the operations you can perform on it.

As data visualizers keen to lay our hands on some interesting datasets, we are avid consumers here, so our HTTP verb of choice is GET and the examples that follow will focus on the fetching of data with various well-known web APIs. Hopefully, some patterns will emerge.

Although the two constraints of stateless URIs and the use of the CRUD verbs is a nice constraint on the shape of RESTful APIs, there still manage to be many variants on the theme.

## Consuming a RESTful Web API with requests

`requests` has a fair number of bells and whistles based around the main HTTP request verbs. For a good overview, see [the requests quickstart](http://docs.python-requests.org/en/latest/user/quickstart/). For the purposes of getting data, you’ll use GET and POST pretty much exclusively, with GET being by a long way the most used verb. POST allows you to emulate web forms, including login details, field values, etc. in the request. For those occasions where you find yourself driving a web form with, for example, lots of options selectors, `requests` makes automation with POST easy. GET covers pretty much everything else, including the ubiquitous [RESTful APIs](http://bit.ly/1a1kVX5), which provide an increasing amount of the well-formed data available on the Web.

## The Worldbank’s climate change APIs

The Worldbank provides global climate modelling data from a comprehensive range of climate models. These canonical datasets can be retrieved from a freely available RESTful API. Let’s see how to use Python and `requests` to make the process more user-friendly and check for well formed requests.

The main documentation for the API can be found [here](https://datahelpdesk.worldbank.org/knowledgebase/articles/902061-climate-data-api). We are interested in getting country specific data so the first thing to note is that all such API calls will have this root URL:

```
CLIMATE_API_URL =\ "http://climatedataapi.worldbank.org/climateweb/rest/v1/country/"
```

Types of data are available with slightly confusing codes. Let’s make them a bit more user-friendly by using a Python dictionary to translate them:

```
TYPES = {'monthly':'mavg', 'yearly': 'annualavg',\
          'monthly_change': 'manom', 'yearly_change': 'annualanom'}
```

We’ll do the same thing with the variables available:

```
VARS = {'rainfall': 'pr', 'temp': 'tas'}
```

There are a limited number of valid start years, separated by twenty years. Let’s store them in a list for validation:

```
VALID_START_YEARS = [1920, 1940, 1960, 1980, 2020, 2040, 2060, 2080]
```

And finally we’ll do the same for valid data-type extenstions and provide some frindlier keys for the main models we’re interested in:

```
VALID_EXTS = ['json', 'csv', 'xml']
MODELS = {'BCM2': 'bccr_bcm2_0', 'CSIRO': 'csiro_mk3_5',\
           'UKMOCM': 'ukmo_hadcm3', 'UKMOGEM': 'ukmo_hadgem1'}
```

With these definitions in place we can construct a function which will take a set of the API’s variables and return the requested data, assuming the request is valid. `get_climate_data` is defined by the following arguments:

```
def get_climate_data(country='USA', typ='monthly', var='temp',\
                        start=2020, model='BCM2', ext='json'):
```

The first thing `get_climate_data` does is check that the variables are valid. If not a Python `Exception` is raised:

```
 if not typ in TYPES.keys():
        raise Exception('invalid type: %s'%typ)

    if not var in VARS.keys():
        raise Exception('invalid variable: %s'%var)

    if start not in VALID_START_YEARS:
        raise Exception('The start date must be one of '\
        + repr(VALID_START_YEARS))

    if model not in MODELS.keys():
        raise Exception('Model must be one of '\
        + repr(MODELS.keys()))
```

If the variables are valid we can construct our request URL, appending a formatted string to the API’s root url. We then get a response from the API using `requests`:

```
 url = CLIMATE_API_URL +\
    f'/{TYPES[typ]}/{VARS[var]}/{start}/{start+19}/{country}.{ext}'
    response = requests.get(url)
```

One more check to make sure this request succeeded:

```
 if not response.status_code == 200:
        raise Exception('Request failed with status code '\
        + str(response.status_code))
```

And finally we filter the resulting `json` data array (one dictionary for each model type) for the model type requested and return the result:

```
 data = {}
    for model_data in response.json():
        if model_data['gcm'] == MODELS[model]:
            data = model_data
            break

    return data
```

We can now use our helper function to retrieve specific data of interest. For example, to find China’s average annual temp, predicted by Australia’s [*https://www.csiro.au/*](https://www.csiro.au/)`CSIRO` institute, for the period 2020-2019:

```
get_climate_data(typ='yearly', start=2020, country="CHN",\
                    model='CSIRO')
url: http://climatedataapi.worldbank.org/climateweb/rest/v1/
    country/annualavg/tas/2020/2039/CHN.json

Out:
{'scenario': 'a2',
 'gcm': 'csiro_mk3_5',
 'variable': 'tas',
 'fromYear': 2020,
 'toYear': 2039,
 'annualData': [8.869213305023123]}
```

We can use our API calling function to do a little dataviz sketch. We’ll use Matplotlib’s [Pyplot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.xhtml) module to demonstrate the difference in predicted monthly temperatures for India, comparing 1980-1999 with 2020-2019\. First we’ll grab the necessary data and store it in a couple of variables:

```
ind_1980 = get_climate_data(typ='monthly', start=1980,\
                                country="IND", model='UKMOCM')

ind_2020 = get_climate_data(typ='monthly', start=2020,\
                                country="IND", model='UKMOCM')
```

Each of the ind_* dictionaries contains a `monthVals` array of monthly data. We can plot this against a numeric array of 12 (months) and use compare the two lines, clearly showing an estimated increase in India’s temperature:

```
import matplotlib.pyplot as plt

months = range(12) # x values to plot against

plt.figure(figsize=(8, 4))
plt.plot(months, ind_1980['monthVals'])
plt.plot(months, ind_2020['monthVals'], linestyle='--')
```

The resulting plot can be seen in [Figure 4-1](#ch04.xhtml_using_worldbank_climate_api) with the dashed line showing the increased 2020 temperatures.

![dvpj 0501b](assets/dvpj_0501b.png)

###### Figure 4-1\. Fetching climate data from the Worldbank’s API

## Getting Country Data for the Nobel Dataviz

There are some national statistics that will come in handy for the Nobel Prize visualization we’re using our toolchain to build. Population sizes, three-letter international codes (e.g., GDR, USA), and geographic centers are potentially useful when you are visualizing an international prize and its distribution. [REST countries](https://restcountries.eu/) is a handy RESTful web resource with various international stats. Let’s use it to grab some data.

Requests to REST countries take the following form:

```
https://restcountries.eu/rest/v1/<field>/<name>?<params>
```

As with the OECD API (see [Link to Come]), we can make a simple calling function to allow easy access to the API’s data, like so:

```
REST_EU_ROOT_URL = "http://restcountries.eu/rest/v1"

def REST_country_request(field='all', name=None, params=None):

    headers={'User-Agent': 'Mozilla/5.0'} 

    if not params:
        params = {}

    if field == 'all':
         response = requests.get(REST_EU_ROOT_URL + '/all')
         return response.json()

    url = '%s/%s/%s'%(REST_EU_ROOT_URL, field, name)
    print('Requesting URL: ' + url)
    response = requests.get(url, params=params, headers=headers)

    if not response.status_code == 200: 
        raise Exception('Request failed with status code ' \
        + str(response.status_code))

     return response.json() # JSON encoded data
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-1)

It’s usually a good idea to specify a valid `User-Agent` in the header of your request. Some sites will reject the request otherwise.

[![2](assets/2.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-2)

Before returning the response, make sure it has an OK (200) HTTP code; otherwise, raise an exception with a helpful message.

With the `REST_country_request` function in hand, let’s get a list of all the countries using the US dollar as currency:

```
response = REST_country_request('currency', 'usd')
response
Out:
[{u'alpha2Code': u'AS',
  u'alpha3Code': u'ASM',
  u'altSpellings': [u'AS',
  ...
  u'capital': u'Pago Pago',
  u'currencies': [u'USD'],
  u'demonym': u'American Samoan',
  ...
  u'latlng': [12.15, -68.266667],
  u'name': u'Bonaire',
  ...
  u'name': u'British Indian Ocean Territory',
  ...
  u'name': u'United States Minor Outlying Islands',
  ...
```

The full dataset at REST countries is pretty small, so for convenience we’ll store a copy as a JSON file. We’ll be using this in later chapters in both exploratory and presentational dataviz:

```
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

Now that we’ve rolled a couple of our own API consumers, let’s take a look at some dedicated libraries that wrap some of the larger web APIs in an easy-to-use form.

# Using Libraries to Access Web APIs

`requests` is capable of negotiating with pretty much all web APIs and often a little function like the one demonstrated in [“The Worldbank’s climate change APIs”](#ch04.xhtml_worldbank_climate_api) is all you need. But as the APIs start adding authentication and the data structures become more complicated, a good wrapper library can save a lot of hassle and reduce the tedious bookkeeping. In this section, I’ll cover a couple of the more popular [wrapper libraries](https://en.wikipedia.org/wiki/Wrapper_library) to give you a feel for the workflow and some useful starting points.

## Using Google Spreadsheets

It’s becoming more common these days to have live datasets *in the cloud*. So, for example, you might find yourself required to visualize aspects of a Google spreadsheet that is the shared data pool for a group. My preference is to get this data out of the Google-plex and into Pandas to start exploring it (see [Chapter 10](#ch10.xhtml_chapter_pandas_exploring)), but a good library will let you access and adapt the data *in-place*, negotiating the web traffic as required.

[Gspread](https://github.com/burnash/gspread) is the best known Python library for accessing Google spreadsheets and makes doing so a relative breeze.

You’ll need [OAuth 2.0](https://en.wikipedia.org/wiki/OAuth) credentials to use the API.^([3](#ch04.xhtml_idm45252308211280)) The most up-to-date guide can be found [here](http://bit.ly/292nobI). Following those instructions should provide a JSON file containing your private key.

You’ll need to install `gspread` and the latest `google-auth` client library. Here’s how to do it with `pip`.

```
$ pip install gspread
$ pip install --upgrade google-auth
```

Depending on your system, you may also need PyOpenSSL:

```
$ pip install PyOpenSSL
```

See [Read the Docs](http://bit.ly/28W0XqK) for more details and troubleshooting.

###### Note

Google’s API assumes that the spreadsheets you are trying to access are owned or shared by your API account, not your personal one. The email address to share the spreadsheet with is available at your [Google developers console](http://bit.ly/28SSIbd) and in the JSON credentials key needed to use the API. It should look something like `account-1@My Project…iam.gserviceaccount.com`.

With those libraries installed, you should be able to access any of your spreadsheets with just a few lines. I’m using the Microbe-scope spreadsheet, which you can see [here](http://bit.ly/1UgxdpH). [Example 4-1](#ch04.xhtml_gspread_access) shows how to load the spreadsheet.

##### Example 4-1\. Opening a Google spreadsheet

```
import gspread

gc = gspread.service_account(\
                   filename='data/google_credentials.json') 

ss = gc.open("Microbe-scope") 
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-1)

The JSON credentials file is the one provided by Google services, usually of the form *My Project-b8ab5e38fd68.json*.

[![2](assets/2.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-2)

Here we’re opening the spreadsheet by name. Alternatives are `open_by_url` or `open_by_id`. See [here](http://gspread.readthedocs.org/en/latest/index.xhtml#gspread.Client) for details.

Now that we’ve got our spreadsheet, we can see the worksheets it contains:

```
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
 <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

With the worksheet `bugs` selected from the spreadsheet, `gspread` allows you to access and change column, row, and cell values (assuming the sheet isn’t read-only). So we can get the values in the second column with the `col_values` command:

```
ws.col_values(1)
Out: [None,
 'grey = not plotted',
 'Anthrax (untreated)',
 'Bird Flu (H5N1)',
 'Bubonic Plague (untreated)',
 'C.Difficile',
 'Campylobacter',
 'Chicken Pox',
 'Cholera',...
```

###### Tip

If you get a `BadStatusLine` error while accessing a Google spreadsheet with `gspread`, it is probably because the session has expired. Reopening the spreadsheet should get things working again. This [outstanding `gspread` issue](http://bit.ly/291Vlch) provides more information.

Although you can use `gspread`’s API to plot directly, using a plot library like Matplotlib, I prefer to send the whole sheet to Pandas, Python’s powerhouse programmatic spreadsheet. This is easily achieved with `gspread`’s `get_all_records`, which returns a list of item dictionaries. This list can be used directly to initialize a Pandas `DataFrame` (see [“The DataFrame”](#ch07.xhtml_pandas_objects)):

```
df = pd.DataFrame(ws.get_all_records())
df.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 41 entries, 0 to 40
Data columns (total 23 columns):
                                          41 non-null object
average basic reproductive rate           41 non-null object
case fatality rate                        41 non-null object
infectious dose                           41 non-null object
...
upper R0                                  41 non-null object
viral load in acute stage                 41 non-null object
yearly fatalities                         41 non-null object
dtypes: object(23)
memory usage: 7.5+ KB
```

In [Chapter 10](#ch10.xhtml_chapter_pandas_exploring) we’ll see how to interactively explore a `DataFrame`’s data.

## Using the Twitter API with Tweepy

The advent of social media has generated a lot of data and an interest in visualizing the social networks, trending hashtags, and media storms contained in them. Twitter’s broadcast network is probably the richest source of cool data visualizations and its API provides tweets^([4](#ch04.xhtml_idm45252307790016)) filtered by user, hashtag, date, and the like.

Python’s Tweepy is an easy-to-use Twitter library that provides a number of useful features, such as a `StreamListener` class for streaming live Twitter updates. To start using it, you’ll need a Twitter access token, which you can acquire by following the instructions [at the Twitter docs](https://dev.twitter.com/oauth/overview/application-owner-access-tokens) to create your Twitter application. Once this application is created you can get the keys and access tokens for your app by clicking on the link [at your Twitter app page](https://apps.twitter.com/).

Tweepy typically requires the four authorization elements shown here:

```
# The user credential variables to access Twitter API
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

With those defined, accessing tweets could hardly be easier. Here we create an OAuth `auth` object using our tokens and keys and use it to start an API session. We can then grab the latest tweets from our timeline:

```
In [0]: import tweepy

        auth = tweepy.OAuthHandler(consumer_key,\
                                   consumer_secret)
        auth.set_access_token(access_token, access_token_secret)

        api = tweepy.API(auth)

        public_tweets = api.home_timeline()
        for tweet in public_tweets:
            print(tweet.text)
```

```
RT @Glinner: Read these tweets https://t.co/QqzJPsDxUD
Volodymyr Bilyachat https://t.co/VIyOHlje6b +1 bmeyer
#javascript
RT @bbcworldservice: If scientists edit genes to
make people healthier does it change what it means to be
human? https://t.co/Vciuyu6BCx h…
RT @ForrestTheWoods:
Launching something pretty cool tomorrow. I'm excited. Keep
...
```

Tweepy’s `API` class offers a lot of convenience methods, which you can check out [in the Tweepy docs](http://docs.tweepy.org/en/v3.2.0/api.xhtml#api-reference). A common visualization is using a network graph to show patterns of friends and followers among Twitter subpopulations. The Tweepy method `followers_ids` (get all users following) and `friends_ids` (get all users being followed) can be used to construct such a network:

```
my_follower_ids = api.get_follower_ids() 

followers_tree = {'followers': []}
for id in my_follower_ids:
    # get the followers of your followers
    try:
         follower_ids = api.get_follower_ids(user_id=id) 
    except tweepy.errors.Unauthorized:
         print("Unauthorized to access user %d's followers"\
               %(id))

    followers_tree['followers'].append(\
        {'id': id, 'follower_ids': follower_ids})
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-1)

Gets a list of your followers’ ids (e.g., `[1191701545, 1554134420, …]`).

[![2](assets/2.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-2)

The first argument to `follower_ids` can be a user id or screen name.

Note that you will probably run into rate limit errors if you try and construct a network for anyone with more than a hundred followers (see [here](https://stackoverflow.com/questions/61278571/understanding-twitter-api-rate-limits-using-sandbox-environment-and-searchtweets) for an explanation). To overcome this you will need to implement some basic rate-limiting to reduce your request count to 180 per 15 minutes. Alternatively you can pay Twitter for a premium account.

By mapping followers of followers, you can create a network of connections that might just reveal something interesting about groups and subgroups clustered about a particular individual or subject. There’s a nice example of just such a Twitter analysis on [Gabe Sawhney’s blog](http://gabesawhney.com/visualizing-twitter-clusters-with-gephi-update/).

One of the coolest features of Tweepy is its `StreamListener` class, which makes it easy to collect and process filtered tweets in real time. Live updates of Twitter streams have been used by many memorable visualizations, such as [tweetping](http://tweetping.net/). Let’s set up a little stream to record tweets mentioning Python, JavaScript, and Dataviz. We’ll just print the results to the screen (in `on_data`) here but you would normally cache them in a file or database (or do both with SQLite)

```
import json

class MyStream(tweepy.Stream):
    """ Customized tweet stream """

    def on_data(self, tweet):
        """Do something with the tweet data..."""
        print(tweet)

    def on_error(self, status):
        return True # keep stream open

stream = MyStream(consumer_key, consumer_secret,\
                     access_token, access_token_secret)
# Start the stream with track list of keywords
stream.filter(track=['python', 'javascript', 'dataviz'])
```

Now that we’ve had a taste of the kind of APIs you might run into during your search for interesting data, let’s look at the primary technique you’ll use if, as is often the case, no one is providing the data you want in a neat, user-friendly form: scraping data with Python.

# Scraping Data

Scraping is the chief metaphor used for the practice of getting data that wasn’t designed to be programmatically consumed off the Web. It is a pretty good metaphor because scraping is often about getting the balance right between removing too much and too little. Creating procedures that extract just the right data, as cleanly as possible, from web pages is a craft skill and often a fairly messy one at that. But the payoff is access to visualizable data that often cannot be acquired in any other way. Approached in the right way, scraping can even have an intrinsic satisfaction.

## Why We Need to Scrape

In an ideal virtual world, online data would be organized in a library, with everything cataloged through a sophisticated Dewey Decimal System for the web page. Unfortunately for the keen data hunter, the Web has grown organically, often unconstrained by considerations of easy data access for the budding data visualizer. So, in reality, the Web resembles a big mound of data, some of it clean and usable (and thankfully this percentage is increasing) but much of it poorly formed and designed for human consumption. And humans are able to parse the kind of messy, poorly formed data that our relatively dumb computers have problems with.^([5](#ch04.xhtml_idm45252307496960))

Scraping is about fashioning selection patterns that grab the data we want and leave the rest behind. If we’re lucky, the web pages containing the data will have helpful pointers, like named tables, specific identities in preference to generic classes, and so on. If we’re unlucky, then these pointers will be missing and we will have to resort to using other patterns or, in the worst case, ordinal specifiers such as *third table in the main div*. These are obviously pretty fragile, and will break if somebody adds a table above the third.

In this section, we’ll tackle a little scraping task, to get the some Nobel Prize winners data. We’ll use Python’s best-of-breed BeautifulSoup for this lightweight scraping foray, saving the heavy guns of Scrapy for the next chapter.

###### Note

The fact that data and images are on the Web does not mean that they are necessarily free to use. For our scraping examples we’ll be using Wikipedia, which allows full reuse under the [Creative Commons license](https://en.wikipedia.org/wiki/Creative_Commons_license). It’s a good idea to make sure anything you scrape is available and, if in doubt, contact the site maintainer. You may be required to at least cite the original author.

## BeautifulSoup and lxml

Python’s key lightweight scraping tools are *BeautifulSoup* and *lxml*. Their primary selection syntax is different but, confusingly, each can use the other’s parsers. The consensus seems to be that lxml’s parser is considerably faster, but BeautifulSoup’s might be more robust when dealing with poorly formed HTML. Personally, I’ve found lxml to be robust enough and its syntax, based on [xpaths](https://en.wikipedia.org/wiki/XPath), more powerful and often more intuitive. I think for someone coming from web development, familiar with CSS and jQuery, selection based on CSS selectors is much more natural. Depending on your system, lxml is usually the default parser for BeautifulSoup. We’ll be using it in the following sections.

BeautifulSoup is part of the Anaconda packages (see [Link to Come]) and easily installed with `pip`:

```
$ pip install beautifulsoup4
$ pip install lxml
```

## A First Scraping Foray

Armed with requests and BeautifulSoup, let’s give ourselves a little task to get the names, years, categories, and nationalities of all the Nobel Prize winners. We’ll start at the [main Wikipedia Nobel Prize page](http://en.wikipedia.org/wiki/List_of_Nobel_laureates). Scrolling down shows a table with all the laureates by year and category, which is a good start to our minimal data requirements.

Some kind of HTML explorer is pretty much a must for web scraping and the best I know is Chrome’s web developer’s Elements tab (see [“The Elements Tab”](#ch03.xhtml_chrome_elements)). [Figure 4-2](#ch04.xhtml_wp_nobel) shows the key elements involved in quizzing a web page’s structure. We need to know how to select the data of interest, in this case a Wikipedia table, while avoiding other elements on the page. Crafting good selector patterns is the key to effective scraping, and highlighting the DOM element using the element inspector gives us both the CSS pattern and, with a right-click, the xpath. The latter is a particularly powerful syntax for DOM element selection and the basis of our industrial-strength scraping solution, *Scrapy*.

![dvpj 0501](assets/dvpj_0501.png)

###### Figure 4-2\. Wikipedia’s main Nobel Prize Page: A and B show the wikitable’s CSS selector. Right-clicking and selecting C (Copy XPath) gives the table’s xpath (`//*[@id="mw-content-text"]/table[1]`). D shows a `thead` tag generated by jQuery.

# Getting the Soup

The first thing you need to do before scraping the web page of interest is to parse it with BeautifulSoup, converting the HTML into a tag tree hierarchy or soup:

```
from bs4 import BeautifulSoup
import requests

BASE_URL = 'http://en.wikipedia.org'
# Wikipedia will reject our request unless we add
# a 'User-Agent' attribute to our http header.
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_Nobel_soup():
    """ Return a parsed tag tree of our Nobel prize page """
    # Make a request to the Nobel page, setting valid headers
    response = requests.get(
        BASE_URL + '/wiki/List_of_Nobel_laureates',
        headers=HEADERS)
    # Return the content of the response parsed by BeautifulSoup
    return BeautifulSoup(response.content, "lxml") 
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO4-1)

The second argument specifies the parser we want to use, namely lxml’s.

With our soup in hand, let’s see how to find our target tags.

# Selecting Tags

BeautifulSoup offers a few ways to select tags from the parsed soup, with subtle differences that can be confusing. Before demonstrating the selection methods, let’s get the soup of our Nobel Prize page:

```
soup = get_Nobel_soup()
```

Our target table (see [Figure 4-2](#ch04.xhtml_wp_nobel)) has two defining classes, `wikitable` and `sortable` (there are some unsortable tables on the page). We can use BeautifulSoup’s `find` method to find the first table tag with those classes. `find` takes a tag name as its first argument and a dictionary with class, id, and other identifiers as its second:

```
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

Although we have successfully found our table by its classes, this method is not very robust. Let’s see what happens when we change the order of our CSS classes:

```
In[4]: soup.find('table', {'class':'sortable wikitable'})
# nothing returned
```

So `find` cares about the order of the classes, using the class string to find the tag. If the classes were specified in a different order—something that might well happen during an HTML edit, then the `find` fails. This fragility makes it difficult to recommend the BeautifulSoup selectors, such as `find` and `find_all`. When doing quick hacking, I find lxml’s [CSS selectors](http://lxml.de/cssselect.xhtml) easier and more intuitive.

Using the soup’s `select` method (available if you specified the lxml parser when creating it), you can specify an HTML element using its CSS class, id, and so on. This CSS selector is converted into the xpath syntax lxml uses internally.^([6](#ch04.xhtml_idm45252307223264))

To get our wikitable, we just select a table in the soup, using the dot notation to indicate its classes:

```
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
 <tr>
 <th>Year</th>
 ...
]
```

Note that `select` returns an array of results, finding all the matching tags in the soup. lxml provides the `select_one` convenience method if you are selecting just one HTML element. Let’s grab our Nobel table and see what headers it has:

```
In[8]: table = soup.select_one('table.sortable.wikitable')

In[9]: table.select('th')
Out[9]:
[<th>Year</th>,
 <th width="18%"><a href="/wiki/..._in_Physics..</a></th>,
 <th width="16%"><a href="/wiki/..._in_Chemis..</a></th>,
 ...
]
```

As a shorthand for `select`, you can call the tag directly on the soup; so these two are equivalent:

```
table.select('th')
table('th')
```

With lxml’s parser, BeautifulSoup provides a number of different filters for finding tags, including the simple string name we’ve just used, searching by [regular expression](https://en.wikipedia.org/wiki/Regular_expression), using a list of tag names, and more. See this [comprehensive list](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#kinds-of-filters) for more details.

As well as lxml’s `select` and `select_one`, there are 10 BeautfulSoup convenience methods for searching the parsed tree. These are essentially variants on `find` and `find_all` that specify which parts of the tree they search. For example, `find_parent` and `find_parents`, rather than looking for descendents down the tree, look for parent tags of the tag being searched. All 10 methods are available in the BeautifulSoup [official docs](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#find-parents-and-find-parent).

Now that we know how to select our Wikipedia table and are armed with lxml’s selection methods, let’s see how to craft some selection patterns to get the data we want.

## Crafting Selection Patterns

Having successfully selected our data table, we now want to craft some selection patterns to scrape the required data. Using the HTML explorer, you can see that the individual winners are contained in `<td>` cells, with an href `<a>` link to Wikipedia’s bio-pages (in the case of individuals). Here’s a typical target row with CSS classes that we can use as targets to get the data in the `<td>` cells.

```
 <tr>
  <td align="center">
   1901
  </td>
  <td>
   <span class="sortkey">
    Röntgen, Wilhelm
   </span>
   <span class="vcard">
    <span class="fn">
     <a href="/wiki/Wilhelm_R%C3%B6ntgen" \
        title="Wilhelm Röntgen">
      Wilhelm Röntgen
     </a>
    </span>
   </span>
  </td>
  <td>
  ...
</tr>
```

If we loop through these data cells, keeping track of their row (year) and column (category), then we should be able to create a list of winners with all the data we specified except nationality.

The following `get_column_titles` function scrapes our table for the Nobel category column headers, ignoring the first Year column. Often the header cell in a Wikipedia table contains a web-linked `'a'` tag; all the Nobel categories fit this model, pointing to their respective Wikipedia pages. If the header is not clickable, we store its text and a null href:

```
def get_column_titles(table):
    """ Get the Nobel categories from the table header """
    cols = []
    for th in table.select_one('tr').select('th')[1:]: 
        link = th.select_one('a')
        # Store the category name and any Wikipedia link it has
        if link:
            cols.append({'name':link.text,\
                         'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO5-1)

We loop through the table head, ignoring the first Year column ([1:]). This selects the column headers shown in [Figure 4-3](#ch04.xhtml_scraping_nobel_table).

Let’s make sure `get_column_titles` is giving us what we want:

```
get_column_titles(table)
Out:
[{'name': 'Physics', \
  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\
  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
```

![dvpj 0502](assets/dvpj_0502.png)

###### Figure 4-3\. Wikipedia’s table of Nobel Prize winners

```
def get_Nobel_winners(table):
    cols = get_column_titles(table)
    winners = []
    for row in table.select('tr')[1:-1]: 
        year = int(row.select_one('td').text) # Gets 1st <td>
        for i, td in enumerate(row.select('td')[1:]): 
            for winner in td.select('a'):
                href = winner.attrs['href']
                if not href.startswith('#endnote'):
                    winners.append({
                        'year':year,
                        'category':cols[i]['name'],
                        'name':winner.text,
                        'link':winner.attrs['href']
                    })
    return winners
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO6-1)

Gets all the Year rows, starting from the second, corresponding to the rows in [Figure 4-3](#ch04.xhtml_scraping_nobel_table).

[![2](assets/2.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO6-2)

Finds the `<td>` data cells shown in [Figure 4-3](#ch04.xhtml_scraping_nobel_table).

Iterating through the year rows, we take the first Year column and then iterate over the remaining columns, using `enumerate` to keep track of our index, which will map to the category column names. We know that all the winner names are contained in an `<a>` tag but that there are occasional extra `<a>` tags beginning with `#endnote`, which we filter for. Finally we append a year, category, name, and link dictionary to our data array. Note that the winner selector has an `attrs` dictionary containing, among other things, the `<a>` tag’s href.

Let’s confirm that `get_Nobel_winners` delivers a list of Nobel Prize winner dictionaries:

```
In [0]: get_Nobel_winners(table)
```

```
[{'year': 1901,
  'category': 'Physics',
  'name': 'Wilhelm Röntgen',
  'link': '/wiki/Wilhelm_R%C3%B6ntgen'},
 {'year': 1901,
  'category': 'Chemistry',
  'name': "Jacobus Henricus van 't Hoff",
  'link': '/wiki/Jacobus_Henricus_van_%27t_Hoff'},
 {'year': 1901,
  'category': 'Physiologyor Medicine',
  'name': 'Emil Adolf von Behring',
  'link': '/wiki/Emil_Adolf_von_Behring'},
 {'year': 1901,
 ...
```

Now that we have the full list of Nobel Prize winners and links to their Wikipedia pages, we can use these links to scrape data from the individuals’ biographies. This will involve making a largish number of requests, and it’s not something we really want to do more than once. The sensible and respectful^([7](#ch04.xhtml_idm45252306419728)) thing is to cache the data we scrape, allowing us to try out various scraping experiments without returning to Wikipedia.

## Caching the Web Pages

It’s easy enough to rustle up a quick cacher in Python, but as often as not it’s easier still to find a better solution written by someone else and kindly donated to the open source community. `requests` has a nice plugin called `requests-cache` that, with a few lines of configuration, will take care of all your basic caching needs.

First we install the plugin using `pip`:

```
$ pip install --upgrade requests-cache
```

`requests-cache` uses [monkey-patching](http://stackoverflow.com/questions/5626193/what-is-a-monkey-patch) to dynamically replace parts of the `requests` API at runtime. This means it can work transparently. You just have to install its cache and then use `requests` as usual, with all the caching being taken care of. Here’s the simplest way to use `requests-cache`:

```
import requests
import requests_cache

requests_cache.install_cache()
# use requests as usual...
```

The `install_cache` method has a number of useful options, including allowing you to specify the cache `backend` (`sqlite`, `memory`, `mongdb`, or `redis`) or set an expiry time (`expiry_after`) in seconds on the caching. So the following creates a cache named `nobel_pages` with an `sqlite` backend and pages that expire in two hours (7,200 s).

```
requests_cache.install_cache('nobel_pages',\
                         backend='sqlite', expire_after=7200)
```

`requests-cache` will serve most of your caching needs and couldn’t be much easier to use. For more details, see [the official docs](https://requests-cache.readthedocs.org/en/latest/user_guide.xhtml) where you’ll also find a little example of request throttling, which is a useful technique when doing bulk scraping.

## Scraping the Winners’ Nationalities

With caching in place, let’s try getting the winners’ nationalities, using the first 50 for our experiment. A little `get_winner_nationality()` function will use the winner links we stored earlier to scrape their page and then use the infobox shown in [Figure 4-4](#ch04.xhtml_country_bio) to get the `Nationality` attribute.

![dvpj 0503](assets/dvpj_0503.png)

###### Figure 4-4\. Scraping a winner’s nationality

###### Note

When scraping, you are looking for reliable patterns and repeating elements with useful data. As we’ll see, the Wikipedia infoboxes for individuals are not such a reliable source, but clicking on a few random links certainly gives that impression. Depending on the size of the dataset, it’s good to perform a few experimental sanity checks. You can do this manually, but, as mentioned at the start of the chapter, this won’t scale or improve your craft skills.

[Example 4-2](#ch04.xhtml_get_winner_nationality) takes one of the winner dictionaries we scraped earlier and returns a name-labeled dictionary with a `Nationality` key if one is found. Let’s run it on the first 50 winners and see how often a `Nationality` attribute is missing:

##### Example 4-2\. Scraping the winner’s country from their biography page

```
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_winner_nationality(w):
    """ scrape biographic data from the winner's wikipedia page """
    response = requests.get('http://en.wikipedia.org' \
                                + w['link'], headers=HEADERS)
    content = response.content.decode('utf-8')
    soup = BeautifulSoup(content)
    person_data = {'name': w['name']}
    attr_rows = soup.select('table.infobox tr') 
    for tr in attr_rows:                        
        try:
            attribute = tr.select_one('th').text
            if attribute == 'Nationality':
                person_data[attribute] = tr.select_one('td').text
        except AttributeError:
            pass

    return person_data
```

[![1](assets/1.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO7-1)

We use a CSS selector to find all the `<tr>` rows of the table with class `infobox`.

[![2](assets/2.png)](#ch04.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO7-2)

Cycles through the rows looking for a Nationality field.

[Example 4-3](#ch04.xhtml_nationality_test) shows that 14 of the 50 first winners failed our attempt to scrape their nationality. In the case of the Institut de Droit International, national affiliation may well be moot, but Theodore Roosevelt is about as American as they come. Clicking on a few of the names shows the problem (see [Figure 4-5](#ch04.xhtml_missing_nationality)). The lack of a standardized biography format means synonyms for *Nationality* are often employed, as in Marie Curie’s *Citizenship*; sometimes no reference is made, as with Niels Finsen; and Randall Cremer has nothing but a photograph in his infobox. We can discard the infoboxes as a reliable source of winners’ nationalities but, as they appeared to be the only regular source of potted data, this sends us back to the drawing board. In the next chapter, we’ll see a successful approach using Scrapy and a different start page.

##### Example 4-3\. Testing for scraped nationalities

```
wdata = []
# test first 50 winners
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # if missing 'Nationality' add to list
    if not w.get('Nationality'):
        missing_nationality.append(w)
# output list
missing_nationality

[{'name': 'Theodor Mommsen'},
 {'name': 'Élie Ducommun'},
 {'name': 'Charles Albert Gobat'},
 {'name': 'Pierre Curie'},
 {'name': 'Marie Curie'},
 {'name': 'Niels Ryberg Finsen'},
 ...
 {'name': 'Theodore Roosevelt'}, ...
```

![dvpj 0504](assets/dvpj_0504.png)

###### Figure 4-5\. Winners without a recorded *nationality*

Although Wikipedia is a relative free-for-all, production-wise, where data is designed for human consumption, you can expect a lack of rigor. Many sites have similar gotchas and as the datasets get bigger, more tests may be needed to find the flaws in a collection pattern.

Although our first scraping exercise was a little artificial in order to introduce the tools, I hope it captured something of the slightly messy spirit of web scraping. The ultimately abortive pursuit of a reliable Nationality field for our Nobel dataset could have been forestalled by a bit of web browsing and manual HTML-source trawling. However, if the dataset were significantly larger and the failure rate a bit smaller, then programmatic detection, which gets easier and easier as you become acquainted with the scraping modules, really starts to deliver.

This little scraping test was designed to introduce BeautifulSoup, and shows that collecting the data we set ourselves requires a little more thought, which is often the case with scraping. In the next chapter, we’ll wheel out the big gun, *Scrapy*, and, with what we’ve learned in this section, harvest the data we need for our Nobel Prize visualization.

# Summary

In this chapter, we’ve seen examples of the most common ways in which data can be sucked out of the Web and into Python containers, databases, or Pandas datasets. Python’s `requests` library is the true workhorse of HTTP negotiation and a fundamental tool in our dataviz toolchain. For simpler, RESTful APIs, consuming data with `requests` is a few lines of Python away. For the more awkward APIs, such as those with potentially complicated authorization, a wrapper library like Tweepy (for Twitter) can save a lot of hassle. Decent wrappers can also keep track of access rates and, where necessary, throttle your requests. This is a key consideration, particularly when there is the possibility of blacklisting unfriendly consumers.

We also started our first forays into data scraping, which is often a necessary fallback where no API exists and the data is for human consumption. In the next chapter, we’ll get all the Nobel Prize data needed for the book’s visualization using Python’s Scrapy, an industrial-strength scraping library.

^([1](#ch04.xhtml_idm45252310284368-marker)) This is actually a [deliberate policy](http://docs.python-requests.org/en/latest/dev/philosophy/#standard-library) of the developers.

^([2](#ch04.xhtml_idm45252310034512-marker)) There are some platform dependencies that might still generate errors. This [Stack Overflow thread](http://stackoverflow.com/questions/29099404/ssl-insecureplatform-error-when-using-requests-package) is a good starting point if you still have problems.

^([3](#ch04.xhtml_idm45252308211280-marker)) OAuth1 access has been deprecated recently.

^([4](#ch04.xhtml_idm45252307790016-marker)) The free API is currently limited to around [350 requests per hour](https://dev.twitter.com/rest/public/rate-limiting).

^([5](#ch04.xhtml_idm45252307496960-marker)) Much of modern Machine Learning and Artificial Intelligence (AI) research is dedicated to creating computer software that can cope with messy, noisy, fuzzy, informal data but, as of this book’s publication, there’s no off-the-shelf solution I know of.

^([6](#ch04.xhtml_idm45252307223264-marker)) This CSS selection syntax should be familiar to anyone who’s used JavaScript’s [jQuery](https://jquery.com/) library and is also similar to that used by [D3](https://d3js.org/).

^([7](#ch04.xhtml_idm45252306419728-marker)) When scraping, you’re using other people’s web bandwidth, which ultimately costs them money. It’s just good manners to try to limit your number of requests.

# Chapter 5\. Heavyweight Scraping with Scrapy

As your scraping goals get more ambitious, hacking solutions with BeautifulSoup and requests can get very messy very fast. Managing the scraped data as requests spawn more requests gets tricky, and if your requests are being made synchronously, things start to slow down rapidly. A whole load of problems you probably hadn’t anticipated start to make themselves known. It’s at this point that you want to turn to a powerful, robust library that solves all these problems and more. And that’s where Scrapy comes in.

Where BeautifulSoup is a very handy little penknife for fast and dirty scraping, Scrapy is a Python library that can do large-scale data scrapes with ease. It has all the things you’d expect, like built-in caching (with expiration times), asynchronous requests via Python’s Twisted web framework, User-Agent randomization, and a whole lot more. The price for all this power is a fairly steep learning curve, which this chapter is intended to smooth, using a simple example. I think Scrapy is a powerful addition to any dataviz toolkit and really opens up possibilities for web data collection, but if you don’t have any need for heavyweight scraping fu right now, it’s fine to assume we’ve collected our Nobel Prize data and proceed to [Link to Come]. Otherwise, let’s buckle our seat belts and see what a real scraping engine can do.

In [“Scraping Data”](#ch04.xhtml_get_data_scraping), we managed to scrape a dataset containing all the Nobel Prize winners by name, year, and category. We did a speculative scrape of the winners’ linked biography pages, which showed that extracting the country of nationality was going to be difficult. In this chapter, we’ll set the bar on our Nobel Prize data a bit higher and aim to scrape objects of the form shown in [Example 5-1](#ch05.xhtml_scrapy_target_JSON).

##### Example 5-1\. Our targeted Nobel JSON object

```
{
  "category": "Physiology or Medicine",
  "country": "Argentina",
  "date_of_birth': "8 October 1927",
  "date_of_death': "24 March 2002",
  "gender": "male",
  "link": "http:\/\/en.wikipedia.org\/wiki\/C%C3%A9sar_Milstein",
  "name": "C\u00e9sar Milstein",
  "place_of_birth": "Bah\u00eda Blanca ,  Argentina",
  "place_of_death": "Cambridge , England",
  "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
  "year": 1984
}
```

In addition to this data, we’ll aim to scrape prize winners’ photos (where applicable) and some potted biographical data (see [Figure 5-1](#ch05.xhtml_scrapy_targets)). We’ll be using the photos and body text to add a little character to our Nobel Prize visualization.

![dvpj 0601](assets/dvpj_0601.png)

###### Figure 5-1\. Scraping targets for the prize winners’ pages

# Setting Up Scrapy

Scrapy should be one of the Anaconda packages (see [Link to Come]) so you should already have it on hand. If that’s not the case, then you can install it with the following `conda` command line:

```
$ conda install -c https://conda.anaconda.org/anaconda scrapy
```

If you’re not using Anaconda, a quick `pip` install will do the job:^([1](#ch05.xhtml_idm45252305907280))

```
$ pip install scrapy
```

With Scrapy installed, you should have access to the `scrapy` command. Unlike the vast majority of Python libraries, Scrapy is designed to be driven from the command line within the context of a scraping project, defined by configuration files, scraping spiders, pipelines, and so on. Let’s generate a fresh project for our Nobel Prize scraping, using the `startproject` option. This is going to generate a project folder, so make sure you run it from a suitable work directory:

```
$ scrapy startproject nobel_winners
New Scrapy project 'nobel_winners' created in:
    /home/kyran/workspace/.../scrapy/nobel_winners

You can start your first spider with:
    cd nobel_winners
    scrapy genspider example example.com
```

As the output of `startproject` says, you’ll want to switch to the *nobel_winners* directory in order to start driving Scrapy.

Let’s take a look at the project’s directory tree:

```
nobel_winners
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       └── __init__.py
└── scrapy.cfg
```

As shown, the project directory has a subdirectory with the same name and a config file *scrapy.cfg*. The *nobel_winners* subdirectory is a Python module (containing an *__init__.py* file) with a few skeleton files and a *spiders* directory, which will contain your scrapers.

# Establishing the Targets

In [“Scraping Data”](#ch04.xhtml_get_data_scraping), we tried to scrape the Nobel winners’ nationalities from their biography pages but found they were missing or inconsistently labeled in many cases (see [Chapter 4](#ch04.xhtml_chapter_getting_data)). Rather than get the country data indirectly, a little Wikipedia searching shows a way through. There is a [page](http://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country) that lists winners by country. The winners are presented in titled, ordered lists (see [Figure 5-2](#ch05.xhtml_scrapy_wiki_list)), not in tabular form, which makes recovering our basic name, category, and year data a little harder. Also the data organization is not ideal (e.g., the country header titles and winner lists aren’t in useful, separate blocks). As we’ll see, a few well-structured Scrapy queries will easily net us the data we need.

[Figure 5-2](#ch05.xhtml_scrapy_wiki_list) shows the starting page for our first spider along with the key elements it will be targeting. A list of country name titles (A) is followed by an ordered list (B) of their Nobel Prize–winning citizens.

In order to scrape the list data, we need to fire up our Chrome browser’s development tools (see [“The Elements Tab”](#ch03.xhtml_chrome_elements)) and inspect the target elements using the Elements tab and its inspector (magnifying glass). [Figure 5-3](#ch05.xhtml_scrapy_wiki_list_source) shows the key HTML targets for our first spider: header titles (`h2`) containing a country name and followed by an ordered list (`ol`) of winners (`li`).

![dvpj 0602](assets/dvpj_0602.png)

###### Figure 5-2\. Scraping Wikipedia’s Nobel Prizes by nationality

![dvpj 0603](assets/dvpj_0603.png)

###### Figure 5-3\. Finding the HTML targets for the wikilist

# Targeting HTML with Xpaths

Scrapy uses [xpaths](https://en.wikipedia.org/wiki/XPath) to define its HTML targets. Xpath is a syntax for describing parts of an X(HT)ML document, and while it can get rather complicated, the basics are straightforward and will often solve the job at hand.

You can get the xpath of an HTML element by using Chrome’s Elements tab to hover over the source and then right-clicking and selecting Copy Xpath. For example, in the case of our Nobel Prize wikilist’s country names (h2 in [Figure 5-3](#ch05.xhtml_scrapy_wiki_list_source)), selecting the xpath of Argentina (the first country) gives the following:

```
//*[@id="mw-content-text"]/div[1]/h3[1]
```

We can use the following xpath rules to decode it:

`//E`

Element `<E>` anywhere in the document (e.g., `//img` gets all images on the page)

`//E[@id="foo"]`

Select element `<E>` with id `foo`

`//*[@id="foo"]`

Select any element with id `foo`

`//E/F[1]`

First child element `<F>` of element `<E>`

`//E/*[1]`

First child of element `<E>`

Following these rules shows that our Argentinian title `//*[@id="mw-content-text"]/div[1]/h3[1]` is the first header (h2) child of the first `div` of the DOM element with id `mw-content-text`. This is equivalent to the following HTML:

```
<div id="mw-content-text">
  <div>
    <h2>
        ...
    </h2>
  </div>
    ...
</div>
```

Note that unlike Python, the xpaths don’t use a zero-based index but make the first member *1*.

## Testing Xpaths with the Scrapy Shell

Getting your xpath targeting right is crucial to good scraping and can involve a degree of iteration. Scrapy makes this process much easier by providing a command-line shell, which takes a URL and creates a response context in which you can try out your xpaths, like so:

```
$ scrapy shell
  https://en.wikipedia.org/wiki/
  List_of_Nobel_laureates_by_country

2021-12-09 14:31:06 [scrapy.utils.log] INFO: Scrapy 2.5.1 started
(bot: nobel_winners)
...

2021-12-09 14:31:07 [scrapy.core.engine] INFO: Spider opened
2021-12-09 14:31:07 [scrapy.core.engine] DEBUG: Crawled (200)
<GET https://en.wikip...List_of_Nobel_laureates_by_country>
(referer: None)
[s] Available Scrapy objects:

[s]   crawler  <scrapy.crawler.Crawler object at 0x3a8f510>
[s]   item {}
[s]   request    <GET https://...Nobel_laureates_by_country>
[s]   response   <200 https://...Nobel_laureates_by_country>
[s]   settings   <scrapy.settings.Settings object at 0x34a98d0>
[s]   spider     <DefaultSpider 'default' at 0x3f59190>

[s] Useful shortcuts:
[s]   shelp()   Shell help (print this help)
[s]   fetch(url[, redirect=True]) Fetch URL and update local objects
(by default, redirects are followed)
[s]   fetch(req)                  Fetch a scrapy.Request and update
[s]   view(response)    View response in a browser

In [1]:
```

Now we have an IPython-based shell with code-complete and syntax highlighting in which to try out our xpath targeting. Let’s grab all the `<h2>` headers on the wiki page:

```
In [1]: h3s = response.xpath('//h3')
```

The resulting `h3s` is a [SelectorList](http://doc.scrapy.org/en/latest/topics/selectors.xhtml#scrapy.selector.SelectorList), a specialized Python `list` object. Let’s see how many headers we have:

```
In [2]: len(h3s)
Out[2]: 91
```

We can grab the first [Selector](http://doc.scrapy.org/en/latest/topics/selectors.xhtml#topics-selectors-ref) object and query its methods and properties in the Scrapy shell by pressing Tab after appending a dot:

```
In [3] h3 = h3s[0]
In [4] h3.
attrib             get                re                 remove             ...
css                getall             re_first           remove_namespaces  ...
extract            namespaces         register_namespace response           ...
```

You’ll often use the `extract` method to get the raw result of the xpath selector:

```
In [5]: h3.extract()
Out[6]:
u'<h3>
  <span class="mw-headline" id="Argentina">Argentina</span>
  <span class="mw-editsection">
  <span class="mw-editsection-bracket">
  ...
  </h3>'
```

This shows that our country headers start on the first `<h3>` and contain a `span` with class `mw-headline`. We can use the presence of the `mw-headline` class as a filter for our country headers and the contents as our country label. Let’s try out an xpath, using the selector’s `text` method to extract the text from the `mw-headline` span. Note that we use the `xpath` method of the `<h3>` selector, which makes the xpath query relative to that element.

```
In [7]: h3_arg = h3
In [8]: country = h3_arg.xpath(\
                         'span[@class="mw-headline"]/text()')\
.extract()
In [9]: country
Out[9]: ['Argentina']
```

The `extract` method returns a list of possible matches, in our case the single `'Argentina'` string. By iterating through the `h3s` list, we can now get our country names.

Assuming we have a country’s `<h3>` header, we now need to get the `<ol>` ordered list of Nobel winners following it ([Figure 5-2](#ch05.xhtml_scrapy_wiki_list) B). Handily, the xpath `following-sibling` selector can do just that. Let’s grab the first ordered list after the Argentina header:

```
In [10]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')
Out[10]: ol_arg
[<Selector xpath='following-sibling::ol[1]' data=u'<ol><li>
<a href="/wiki/C%C3%A9sar_Milst'>]
```

Looking at the truncated data for `ol_arg` shows that we have selected an ordered list. Note that even though there’s only one `Selector`, `xpath` still returns a `SelectorList`. For convenience, you’ll generally just select the first member directly:

```
In [11]: ol_arg = h2_arg.xpath('following-sibling::ol[1]')[0]
```

Now that we’ve got the ordered list, let’s get a list of its member `<li>` elements:

```
In [12]: lis_arg = ol_arg.xpath('li')
In [13]: len(lis_arg)
Out[13]: 5
```

Let’s examine one of those list elements using `extract`. As a first test, we’re looking to scrape the name of the winner and capture the list element’s text.

```
In [14]: li = lis_arg[0] # select the first list element
In [15]: li.extract()
Out[15]:
'<li><a href="/wiki/C%C3%A9sar_Milstein"
         title="C\xe9sar Milstein">C\xe9sar Milstein</a>,
         Physiology or Medicine, 1984</li>'
```

Extracting the list element shows a standard pattern: a hyperlinked name to the winner’s Wikipedia page followed by a comma-separated winning category and year. A robust way to get the winning name is just to select the text of the list element’s first `<a>` tag:

```
In [16]: name = li.xpath('a//text()')[0].extract()
In [17]: name
Out[17]: 'César Milstein'
```

It’s often useful to get all the text in, for example, a list element, stripping the various HTML `<a>`, `<span>`, and other tags. `descendent-or-self` gives us a handy way of doing this, producing a list of the descendents’ text:

```
In [18]: list_text = li.xpath('descendant-or-self::text()')\
.extract()
In [19]: list_text
Out[19]: ['César Milstein', '*, Physiology or Medicine, 1984']
```

We can get the full text by joining the list elements together:

```
In [20]: ' '.join(list_text)
Out[20]: 'César Milstein *, Physiology or Medicine, 1984'
```

Note that the first item of `list_text` is the winner’s name, giving us another way to access it if, for example, it were missing a hyperlink.

Now that we’ve established the xpaths to our scraping targets (the name and link text of the Nobel Prize winners), let’s incorporate them into our first Scrapy spider.

## Selecting with Relative Xpaths

As just shown, Scrapy `xpath` selections return lists of selectors which, in turn, have their own `xpath` methods. When using the `xpath` method, it’s important to be clear about relative and absolute selections. Let’s make the distinction clear using the Nobel page’s table of contents as an example.

The table of contents has the following structure:

```
<div id='toc'... >
  ...
   <ul ... >
     <li ... >
       <a href='Argentina'> ... </a>
     </li>
     ...
   </ul>
  ...
</div>
```

We can select the table of contents of the Nobel wikipage using a standard `xpath` query on the response, and getting the `div` with id `toc`.

```
In [21]: toc = response.xpath('//div[@id="toc"]')[0]
```

If we want to get all the country `<li>` list tags, we can use a relative `xpath` on the selected `toc` div. Looking at the html in [Figure 5-3](#ch05.xhtml_scrapy_wiki_list_source) shows that the unordered list `ul` of countries is the first list member of the second list item of the table of content’s top list. This list can be selected by the following equivalent xpaths, both selecting children of the current `toc` selection relatively:

```
In [22]: lis = toc.xpath('.//ul/li[2]/ul/li')
In [23]: lis = toc.xpath('ul/li[2]/ul/li')
In [24]: len(lis)
Out[24]: 79 # the number of countries in the table of contents
```

A common mistake is to use a nonrelative `xpath` selector on the current selection, which selects from the whole document, in this case getting all unordered (`<ul>`) `<li>` tags:

```
In [25]: lis = toc.xpath('//ul/li')
In [26]: len(lis)
OUt[26]: 251
```

Errors made from mistaking relative and nonrelative queries crop up a lot in the forums, so it’s good to be very aware of the distinction and watch those dots.

###### Tip

Getting the right xpath expression for your target element(s) can be a little tricky, and those difficult edge cases can demand a complex nest of clauses. The use of a well-written cheat sheet can be a great help here, and thankfully there are many good xpath ones. A very nice selection can be found [here](https://devhints.io/xpath).

# A First Scrapy Spider

Armed with a little xpath knowledge, let’s produce our first scraper aiming to get the country and link text for the winners ([Figure 5-2](#ch05.xhtml_scrapy_wiki_list) A and B).

Scrapy calls its scrapers *spiders*, each of which is a Python module placed in the *spiders* directory of your project. We’ll call our first scraper *nwinner_list_spider.py*:

```
.
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       |── __init__.py
│       └── nwinners_list_spider.py <---
└── scrapy.cfg
```

Spiders are subclassed `scrapy.Spider` classes, and any placed in the *spiders* directory will be automatically detected by Scrapy and made accessible by name to the `scrapy` command.

The basic Scrapy spider shown in [Example 5-2](#ch05.xhtml_scrapy_spider) follows a pattern you’ll be using with most of your spiders. First you subclass a Scrapy `item` to create fields for your scraped data (section A in [Example 5-2](#ch05.xhtml_scrapy_spider)). You then create a named spider by subclassing `scrapy.Spider` (section B in [Example 5-2](#ch05.xhtml_scrapy_spider)). You will use the spider’s name when calling `scrapy` from the command line. Each spider has a `parse` method, which deals with the HTTP requests to a list of start URLs contained in a `start_url` class attribute. In our case, the start URL is the Wikipedia page for Nobel laureates by country.

##### Example 5-2\. A first Scrapy spider

```
# nwinners_list_spider.py

import scrapy
import re
# A. Define the data to be scraped
class NWinnerItem(scrapy.Item):
    country = scrapy.Field()
    name = scrapy.Field()
    link_text = scrapy.Field()

# B Create a named spider
class NWinnerSpider(scrapy.Spider):
    """ Scrapes the country and link text of the Nobel-winners. """

    name = 'nwinners_list'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org ... of_Nobel_laureates_by_country"
    ]
    # C A parse method to deal with the HTTP response
    def parse(self, response):

         h3s = response.xpath('//h3') 

         for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'\
            'text()').extract() 
            if country:
                winners = h2.xpath('following-sibling::ol[1]') 
                for w in winners.xpath('li'):
                    text = w.xpath('descendant-or-self::text()')\
                    .extract()
                    yield NWinnerItem(
                        country=country[0], name=text[0],
                        link_text = ' '.join(text)
                        )
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO1-1)

Gets all the `<h3>` headers on the page, most of which will be our target country titles.

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO1-2)

Where possible, gets the text of the `<h3>` element’s child `<span>` with class `mw-headline`.

[![3](assets/3.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO1-3)

Gets the list of country winners.

The `parse` method in [Example 5-2](#ch05.xhtml_scrapy_spider) receives the response from an HTTP request to the Wikipedia Nobel Prize page and yields Scrapy items, which are then converted to JSON objects and appended to the output file, a JSON array of objects.

Let’s run our first spider to make sure we’re correctly parsing and scraping our Nobel data. First navigate to the *nobel_winners* root directory (containing the *scrapy.cfg* file) of the scraping project. Let’s see what scraping spiders are available:

```
$ scrapy list
nwinners_list
```

As expected, we have one `nwinners_list` spider sitting in the *spiders* directory. To start it scraping, we use the `crawl` command and direct the output to a *nwinners.json* file. By default, we get a lot of Python logging information accompanying the crawl:

```
$ scrapy crawl nwinners_list -o nobel_winners.json
2021- ... [scrapy] INFO: Scrapy started (bot: nobel_winners)
...
2021- ... [nwinners_list] INFO: Closing spider (finished)
2021- ... [nwinners_list] INFO: Dumping Scrapy stats:
        {'downloader/request_bytes': 1147,
         'downloader/request_count': 4,
         'downloader/request_method_count/GET': 4,
         'downloader/response_bytes': 66459,
         ...
         'item_scraped_count': 1169, 
2021- ...  [scrapy.core.engine] INFO: Spider closed (finished)
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO2-1)

We scraped 1,169 Nobel winners from the page.

The output of the scrapy `crawl` shows 1,169 items successfully scraped. Let’s look at our JSON output file to make sure things have gone according to plan:

```
$ head nobel_winners.json
[{"country": "Argentina",
  "link_text": "C\u00e9sar Milstein , Physiology or Medicine,"\
  " 1984",
  "name": "C\u00e9sar Milstein"},
 {"country": "Argentina",
  "link_text": "Adolfo P\u00e9rez Esquivel , Peace, 1980",
  "name": "Adolfo P\u00e9rez Esquivel"},
  ...
```

As you can see, we have an array of JSON objects with the four key fields present and correct.

Now that we have a spider that successfully scrapes the list data for all the Nobel winners on the page, let’s start refining it to grab all the data we are targeting for our Nobel Prize visualization (see [Example 5-1](#ch05.xhtml_scrapy_target_JSON) and [Figure 5-1](#ch05.xhtml_scrapy_targets)).

First, let’s add all the data we plan to scrape as fields to our `scrapy.Item`:

```
...
class NWinnerItem(scrapy.Item):
    name = scrapy.Field()
    link = scrapy.Field()
    year = scrapy.Field()
    category = scrapy.Field()
    country = scrapy.Field()
    gender = scrapy.Field()
    born_in = scrapy.Field()
    date_of_birth = scrapy.Field()
    date_of_death = scrapy.Field()
    place_of_birth = scrapy.Field()
    place_of_death = scrapy.Field()
    text = scrapy.Field()
...
```

It’s also sensible to simplify the code a bit and use a dedicated function, `process_winner_li`, to process the winners’ link text. We’ll pass a link selector and country name to it and return a dictionary containing the scraped data:

```
...

def parse(self, response):

    h3s = response.xpath('//h3')

    for h3 in h3s:
        country = h3.xpath('span[@class="mw-headline"]/text()')\
        .extract()
        if country:
            winners = h3.xpath('following-sibling::ol[1]')
            for w in winners.xpath('li'):
                wdata = process_winner_li(w, country[0])
                ...
```

The `process_winner_li` method is shown in [Example 5-3](#ch05.xhtml_scrapy_process_li). A `wdata` dictionary is filled with information extracted from the winner’s `li` tag, using a couple of regexes to find the prize year and category.

##### Example 5-3\. Processing a winner’s list item

```
# ...
import re
BASE_URL = 'http://en.wikipedia.org'
# ...

def process_winner_li(w, country=None):
    """
    Process a winner's <li> tag, adding country of birth or
    nationality, as applicable.
    """
    wdata = {}
    # get the href link-adress from the <a> tag
    wdata['link'] = BASE_URL + w.xpath('a/@href').extract()[0] 

    text = ' '.join(w.xpath('descendant-or-self::text()')\
         .extract())
    # get comma-delineated name and strip trailing whitespace
    wdata['name'] = text.split(',')[0].strip()

    year = re.findall('\d{4}', text) 
    if year:
        wdata['year'] = int(year[0])
    else:
        wdata['year'] = 0
        print('Oops, no year in ', text)

    category = re.findall(
            'Physics|Chemistry|Physiology or Medicine|Literature|'\
            'Peace|Economics',
                text) 
    if category:
        wdata['category'] = category[0]
    else:
        wdata['category'] = ''
        print('Oops, no category in ', text)

    if country:
         if text.find('*') != -1: 
             wdata['country'] = ''
             wdata['born_in'] = country
         else:
             wdata['country'] = country
             wdata['born_in'] = ''

    # store a copy of the link's text-string for any manual corrections
    wdata['text'] = text
    return wdata
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO3-1)

To grab the `href` attribute from the list item’s `<a>` tag (`<li><a href=`*`/wiki…`*`>[winner name]</a>…`), we use the xpath attribute referent @.

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO3-2)

Here, we use `re`, Python’s built-in regex library, to find the four-digit year strings in the list item’s text.

[![3](assets/3.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO3-3)

Another use of the regex library to find the Nobel prize category in the text.

[![4](assets/4.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO3-4)

An asterisk following the winner’s name is used to indicate that the country is the winner’s by birth—not nationality—at the time of the prize (e.g., `"William Lawrence Bragg*, Physics, 1915"` in the list for Australia).

[Example 5-3](#ch05.xhtml_scrapy_process_li) returns all the winners’ data available on the main Wikipedia Nobels by Country page—that is, the name, year, category, country (country of birth or country of nationality when awarded the prize), and a link to the individual winners’ pages. We’ll need to use this last information to get those biographical pages and use them to scrape our remaining target data (see [Example 5-1](#ch05.xhtml_scrapy_target_JSON) and [Figure 5-1](#ch05.xhtml_scrapy_targets)).

# Scraping the Individual Biography Pages

The main Wikipedia Nobels by Country page gave us a lot of our target data, but the winner’s date of birth, date of death (where applicable), and gender are still to be scraped. It is hoped that this information is available, either implicitly or explicitly, on their biography pages (for nonorganization winners). Now’s a good time to fire up Chrome’s Elements tab and take a look at those pages to work out how we’re going to extract the desired data.

We saw in the last chapter ([Chapter 4](#ch04.xhtml_chapter_getting_data)) that the visible information boxes on individual’s pages are not a reliable source of information and are often missing entirely. Until recently,^([3](#ch05.xhtml_idm45252304566096)) a hidden `persondata` table (see [Figure 5-4](#ch05.xhtml_scrapy_persondata)) gave fairly reliable access to such information as place of birth, date of death, and the like. Unfortunately, this handy resource has been deprecated.^([4](#ch05.xhtml_idm45252304564160)) The good news is that this is part of an attempt to improve the categorization of biographical information by giving it a dedicated space in [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page), Wikipedia’s central storage for its structured data.

![dvpj 0604](assets/dvpj_0604.png)

###### Figure 5-4\. A Nobel Prize winner’s hidden persondata table

Examining Wikipedia’s biography pages with Chrome’s Elements tab shows a link to the relevant Wikidata item (see [Figure 5-5](#ch05.xhtml_scrapy_wikidata_link)), which takes you to the biographical data held at [*https://www.wikidata.org*](https://www.wikidata.org). By following this link, we can scrape whatever we find there, which we hope will be the bulk of our target data—significant dates and places (see [Example 5-1](#ch05.xhtml_scrapy_target_JSON)).

![dvpj 0605](assets/dvpj_0605.png)

###### Figure 5-5\. Hyperlink to the winner’s Wikidata

Following the link to Wikidata shows a page containing fields for the data we are looking for, such as the date of birth of our prize winner. As [Figure 5-6](#ch05.xhtml_scrapy_wikidata) shows, the properties are embedded in a nest of computer-generated HTML, with related codes, which we can use as a scraping identifier (e.g., date of birth has the code `P569`).

![dvpj 0606](assets/dvpj_0606.png)

###### Figure 5-6\. Biographical properties at Wikidata

As [Figure 5-7](#ch05.xhtml_scrapy_wikidata_xpath) shows, the actual data we want, in this case a date string, is contained in a further nested branch of HTML, within its respective property tag. By selecting the `div` and right-clicking, we can store the element’s xpath and use that to tell Scrapy how to get the data it contains.

![dvpj 0607](assets/dvpj_0607.png)

###### Figure 5-7\. Getting the xpath for a Wikidata property

Now that we have the xpaths necessary to find our scraping targets, let’s put it all together and see how Scrapy chains requests, allowing for complex, multipage scraping operations.

# Chaining Requests and Yielding Data

In this section we’ll see how to chain Scrapy requests, allowing us to follow hyperlinks, scraping data as we go. First let’s enable Scrapy’s page caching. While experimenting with xpath targets, we want to limit the number of calls to Wikipedia, and it’s good manners to store our fetched pages. Unlike some datasets out there, our Nobel Prize winners change but once a year.^([5](#ch05.xhtml_idm45252304463568))

## Caching Pages

As you might expect, Scrapy has a [sophisticated caching system](http://bit.ly/1UAqGVp) that gives you fine-grained control over your page caching (e.g., allowing you to choose between database or filesystem storage backends, how long before your pages are expired, etc.). It is implemented as [middleware](http://bit.ly/261CIhH) enabled in our project’s `settings.py` module. There are various options available but for the purposes of our Nobel scraping, simply setting `HTTPCACHE_ENABLED` to `True` will suffice:

```
# -*- coding: utf-8 -*-

# Scrapy settings for nobel_winners project
#
# This file contains only the most important settings by
# default. All the other settings are documented here:
#
#     http://doc.scrapy.org/en/latest/topics/settings.xhtml
#

BOT_NAME = 'nobel_winners'

SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

# Crawl responsibly by identifying yourself
# (and your website) on the user-agent
#USER_AGENT = 'nobel_winners (+http://www.yourdomain.com)'

HTTPCACHE_ENABLED = True
```

Check out the full range of Scrapy middleware [in Scrapy’s documentation](http://bit.ly/1PypUlU).

Having ticked the caching box, let’s see how to chain Scrapy requests.

## Yielding Requests

Our existing spider’s `parse` method cycles through the Nobel winners, using the `process_winner_li` method to scrape the country, name, year, category, and biography-hyperlink fields. We now want to use the biography hyperlinks to generate a Scrapy request that will fetch the bio-pages and send them to a custom method for scraping.

Scrapy implements a Pythonic pattern for chaining requests, using Python’s `yield` statement to create a generator,^([6](#ch05.xhtml_idm45252304432176)) allowing Scrapy to easily consume any extra page requests we make. [Example 5-4](#ch05.xhtml_scrapy_yield) shows the pattern in action.

##### Example 5-4\. Yielding a request with Scrapy

```
class NWinnerSpider(scrapy.Spider):
    name = 'nwinners_full'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_laureates" \
        "_by_country"
    ]

    def parse(self, response):

        h3s = response.xpath('//h3')
        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]/text()')
                      .extract()
            if country:
                winners = h2.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    wdata = process_winner_li(w, country[0])
                    request = scrapy.Request( 
                        wdata['link'],
                        callback=self.parse_bio, 
                        dont_filter=True)
                    request.meta['item'] = NWinnerItem(**wdata) 
                    yield request 

    def parse_bio(self, response):
        item = response.meta['item'] 
        ...
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO4-1)

Makes a request to the winner’s biography page, using the link (`wdata[`*`link`*`]`) scraped from `process_winner_li`.

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO4-2)

Sets the callback function to handle the response.

[![3](assets/3.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO4-3)

Creates a Scrapy `Item` to hold our Nobel data and initializes it with the data just scraped from `process_winner_li`. This `Item` data is attached to the metadata of the request to allow any response access to it.

[![4](assets/4.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO4-4)

By yielding the request, we make the `parse` method a generator of consumable requests.

[![5](assets/5.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO4-5)

This method handles the callback from our bio-link request. In order to add scraped data to our Scrapy `Item`, we first retrieve it from the `response` metadata.

Our investigation of the Wikipedia pages in [“Scraping the Individual Biography Pages”](#ch05.xhtml_scrapy_indiv_bios) showed that we need to locate a winner’s Wikidata link from their biography page and use it to generate a request. We will then scrape the date, place, and gender data from the response.

[Example 5-5](#ch05.xhtml_scrapy_wikidata_source) shows `parse_bio` and `parse_wikidata`, the two methods used to scrape our winners’ biographical data. `parse_bio` uses the scraped Wikidata link to request the Wikidata page, yielding the `request` as it in turn was yielded in the `parse` method. At the end of the request chain, `parse_wikidata` retrieves the item and fills in any of the fields available from Wikidata, eventually yielding the item to Scrapy.

##### Example 5-5\. Parsing the winners’ biography data

```
# ...

    def parse_bio(self, response):

        item = response.meta['item']
        href = response.xpath("//li[@id='t-wikibase']/a/@href") 
               .extract()
        if href:
            url = href[0] 
            wiki_code = url.split('/')[-1]
            request = scrapy.Request(href[0],\
                          callback=self.parse_wikidata,\ 
                          dont_filter=True)
            request.meta['item'] = item
            yield request

    def parse_wikidata(self, response):

        item = response.meta['item']
        property_codes = [ 
            {'name':'date_of_birth', 'code':'P569'},
            {'name':'date_of_death', 'code':'P570'},
            {'name':'place_of_birth', 'code':'P19', 'link':True},
            {'name':'place_of_death', 'code':'P20', 'link':True},
            {'name':'gender', 'code':'P21', 'link':True}
          ]

        for prop in property_codes:

            link_html = ''
            if prop.get('link'):
                link_html = '/a'
            # select the div with a property-code id
            code_block = response.xpath('//*[@id="%s"]'%(prop['code']))
            # continue if the code_block exists
            if code_block:
            # We can use the css selector, which has superior class
            # selection
                values = code_block.css('.wikibase-snakview-value')
            # the first value corresponds to the code property\
            # (e.g. '10 August 1879')
                value = values[0]
                prop_sel = value.xpath('.%s/text()'%link_html)
                if prop_sel:
                    item[prop['name']] = prop_sel[0].extract()

        yield item 
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO5-1)

Extracts the link to Wikidata identified in [Figure 5-5](#ch05.xhtml_scrapy_wikidata_link).

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO5-2)

Extract the wiki_code from the url, e.g. [*http://wikidata.org/wiki/Q155525*](http://wikidata.org/wiki/Q155525) → Q155525.

[![3](assets/3.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO5-3)

Uses the Wikidata link to generate a request with our spider’s `parse_wikidata` as a callback to deal with the response.

[![4](assets/4.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO5-4)

These are the property codes we found earlier (see [Figure 5-6](#ch05.xhtml_scrapy_wikidata)), with names corresponding to fields in our Scrapy item, `NWinnerItem`. Those with a `True` `link` attribute are contained in `<a>` tags.

[![5](assets/5.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO5-5)

Finally we yield the item, which at this point should have all the target data available from Wikipedia.

With our request chain in place, let’s check that the spider is scraping our required data:

```
$ scrapy crawl nwinners_full
2021-... [scrapy] ... started (bot: nobel_winners)
...
2021-... [nwinners_full] DEBUG: Scraped from
         <200 https://www.wikidata.org/wiki/Q155525>
  {'born_in': '',
   'category': u'Physiology or Medicine',
   'date_of_birth': u'8 October 1927',
   'date_of_death': u'24 March 2002',
   'gender': u'male',
   'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
   'name': u'C\xe9sar Milstein',
   'country': u'Argentina',
   'place_of_birth': u'Bah\xeda Blanca',
   'place_of_death': u'Cambridge',
   'text': u'C\xe9sar Milstein , Physiology or Medicine, 1984',
   'year': 1984}
2021-... [nwinners_full] DEBUG: Scraped from
         <200 https://www.wikidata.org/wiki/Q193672>
 {'born_in': '',
  'category': u'Peace',
  'date_of_birth': u'1 November 1878',
  'date_of_death': u'5 May 1959',
  'gender': u'male',
  'link': u'http://en.wikipedia.org/wiki/Carlos_Saavedra_Lamas',
  ...
```

Things are looking good. With the exception of the `born_in` field, which is dependent on a name in the main Wikipedia Nobel Prize winners list having an asterisk, we’re getting all the data we were targeting. This dataset is now ready to be cleaned by Pandas in the coming chapter.

Now that we’ve scraped our basic biographical data for the Nobel Prize winners, let’s go scrape our remaining targets, some biographical body text, and a picture of the great man or woman, where available.

# Scrapy Pipelines

In order to add a little personality to our Nobel Prize visualization, it would be good to have a little biographical text and an image of the winner. Wikipedia’s biographical pages generally provide these things, so let’s go about scraping them.

Up to now, our scraped data has been text strings. In order to scrape images in their various formats, we need to use a Scrapy *pipeline*. [Pipelines](http://doc.scrapy.org/en/latest/topics/item-pipeline.xhtml) provide a way of post-processing the items we have scraped, and you can define any number of them. You can write your own or take advantage of those already provided by Scrapy, such as the `ImagesPipeline` we’ll be using.

In its simplest form, a pipeline need only define a `process_item` method. This receives the scraped items and the spider object. Let’s write a little pipeline to reject genderless Nobel Prize winners (so we can omit prizes given to organizations rather than individuals) using our existing `nwinners_full` spider to deliver the items. First we add a `DropNonPersons` pipeline to the `pipelines.py` module of our project:

```
# nobel_winners/nobel_winners/pipelines.py

# Define your item pipelines here
#
# Don't forget to add your pipeline to the ITEM_PIPELINES setting
# See: http://doc.scrapy.org/en/latest/topics/item-pipeline.xhtml

from scrapy.exceptions import DropItem

class DropNonPersons(object):
    """ Remove non-person winners """

    def process_item(self, item, spider):
        if not item['gender']:               
            raise DropItem("No gender for %s"%item['name'])
        return item 
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO6-1)

If our scraped item failed to find a gender property at Wikidata, it is probably an organization such as the Red Cross. Our visualization is focused on individual winners, so here we use `DropItem` to remove the item from our output stream.

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO6-2)

We need to return the item to further pipelines or for saving by Scrapy.

As mentioned in the `pipelines.py` header, in order to add this pipeline to the spiders of our project, we need to register it in the `settings.py` module by adding it to a `dict` of pipelines and setting it to active (`1`):

```
# nobel_winners/nobel_winners/settings.py

BOT_NAME = 'nobel_winners'
SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

HTTPCACHE_ENABLED = True
ITEM_PIPELINES = {'nobel_winners.pipelines.DropNonPersons':300}
```

Now that we’ve got the basic workflow for our pipelines, let’s add a useful one to our project.

# Scraping Text and Images with a Pipeline

We now want to scrape the winners’ biography and photos (see [Figure 5-1](#ch05.xhtml_scrapy_targets)), where available. We can scrape the biographical text using the same method as our last spider, but the photos are best dealt with by an image pipeline.

We could easily write our own pipeline to take a scraped image URL, request it from Wikipedia, and save to disk, but to do it properly requires a bit of care. For example, we would like to avoid reloading an image that was recently downloaded or hasn’t changed in the meantime. Some flexibility in specifying where to store the images is a useful feature. It would also be good to have the option of converting the images into a common format (e.g., JPG or PNG) or of generating thumbnails. Luckily, Scrapy provides an `ImagesPipeline` object with all this functionality and more. This is one of its [media pipelines](http://doc.scrapy.org/en/latest/topics/media-pipeline.xhtml), which includes a `FilesPipeline` for dealing with general files.

We could add the image and biography-text scraping to our existing `nwinners_full` spider, but that’s starting to get a little large, and segregating this character data from the more formal categories makes sense. So we’ll create a new spider called `nwinners_minibio` that will reuse parts of the previous spider’s `parse` method in order to loop through the Nobel winners.

As usual, when creating a Scrapy spider, our first job is to get the xpaths for our scraping targets—in this case, where available that’s the first part of the winners’ biographical text and a photograph of them. To do this, we fire up Chrome Elements and explore the HTML source of the biography pages looking for the targets shown in [Figure 5-8](#ch05.xhtml_scrapy_crick).

![dvpj 0608](assets/dvpj_0608.png)

###### Figure 5-8\. The target elements for our biography scraping: the first part of the biography (A) marked by a stop-point (B), and the winner’s photograph (C)

```
<div id="mw-content-text">
  <div class="mw-parser-output">
    ...
    <table class="infobox biography vcard">...</table>
    /* target paragraphs: */
    <p>...</p>
    <p>...</p>
    <p>...</p>
    <div id="toc">...</div>
  ...
  </div>
</div>
```

Investigating with Chrome Elements (see [???](#ch05.xhtml_scrapy_bio_paras)) shows the biographical text ([Figure 5-8](#ch05.xhtml_scrapy_crick) A) is contained in child paragraphs of the `div` with class `mw-parser-output` which is a child of the `div` with id `mw-content-text`. The paragraphs are sandwiched between a `table` with class `infobox` and a table-of-contents `div` with id `toc`. We can use the xpath `following-sibling` and `preceding-sibling` operators to craft a selector that captures the target paragraphs:

```
 ps = response.xpath(\
    '//*[@id="mw-content-text"]/div/table/following-sibling::p'\ 
    '[not(preceding-sibling::div[@id="toc"])]').extract() 
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO7-1)

All paragraphs following the first table in the child div of the div with id *`mw-content-text`* …

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO7-2)

Exclude (not) all paragraphs that have a preceding sibling `div` with id `toc`.

Testing this with the scrapy shell shows it consistently captures the Nobel winners’ mini bios.

Further exploration of the winners’ pages shows that their photos ([Figure 5-8](#ch05.xhtml_scrapy_crick) C) are contained in a table of class `infobox` and are the only image tags (`<img>`) in that table:

```
<table class="infobox biography vcard">
  ...
        <img alt="Francis Crick crop.jpg" src="//upload..." />
  ...
</table>
```

The xpath `'//table[contains(@class,"infobox")]//img/@src` will get the source address of the image.

As with our first spider, we first need to declare a Scrapy `Item` to hold our scraped data. We’ll scrape the bio-link and name of the winner, which we can use as identifiers for the image and text. We also need somewhere to store our `image-urls` (though we will only scrape one bio-image, I’ll cover the multiple-image use case), the resultant images references (a file path), and a `bio_image` field to store the particular image we’re interested in:

```
import scrapy
import re

BASE_URL = 'http://en.wikipedia.org'

class NWinnerItemBio(scrapy.Item):
    link = scrapy.Field()
    name = scrapy.Field()
    mini_bio = scrapy.Field()
    image_urls = scrapy.Field()
    bio_image = scrapy.Field()
    images = scrapy.Field()
...
```

Now we reuse the scraping loop over our Nobel Prize winners (see [Example 5-4](#ch05.xhtml_scrapy_yield) for details), this time yielding a request to our new `get_mini_bio` method, which will scrape the image URLs and bio text:

```
class NWinnerSpiderBio(scrapy.Spider):

    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_" \
        "laureates_by_country"
    ]

    def parse(self, response):

        filename = response.url.split('/')[-1]
        h3s = response.xpath('//h3')

        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'\
            'text()').extract()
            if country:
                winners = h3.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    wdata = {}
                    wdata['link'] = BASE_URL + \
                    w.xpath('a/@href').extract()[0]
                    # Process the winner's bio page with
                    # the get_mini_bio method
                    request = scrapy.Request(wdata['link'],
                                  callback=self.get_mini_bio)
                    request.meta['item'] = NWinnerItemBio(**wdata)
                    yield request
```

Our `get_mini_bio` method will add any available photo URLs to the `image_urls` list and add all paragraphs of the biography up to the `<p></p>` stop-point to the item’s `mini_bio` field:

```
...
    def get_mini_bio(self, response):
        """ Get the winner's bio-text and photo """

        BASE_URL_ESCAPED = 'http:\/\/en.wikipedia.org'
        item = response.meta['item']
        item['image_urls'] = []
        img_src = response.xpath(\
            '//table[contains(@class,"infobox")]//img/@src') 
        if img_src:
            item['image_urls'] = ['http:' +\
             img_src[0].extract()]

        ps = response.xpath(
            '//*[@id="mw-content-text"]/div/table/following-sibling::p[not(preceding-sibling::div[@id="toc"])]').extract() 
        # Concatenate the biography paragraphs for a mini_bio string
        mini_bio = ''
        for p in ps:
            mini_bio += p
        # correct for wiki-links
        mini_bio = mini_bio.replace('href="/wiki', 'href="'
                       + BASE_URL + '/wiki"') 
        mini_bio = mini_bio.replace('href="#',\
         'href="' + item['link'] + '#"')
        item['mini_bio'] = mini_bio
        yield item
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO8-1)

Targets the first (and only) image in the table of class `infobox` and gets its source (`src`) attribute (e.g., `<img src=`*`//upload.wikimedia.org/…/Max_Perutz.jpg`*`…`).

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO8-2)

Grab our mini bio paragraphs in a sibling sandwich.

[![3](assets/3.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO8-3)

Replaces Wikipedia’s internal hrefs (e.g., */wiki/…*) with the full addresses our visualization will need.

With our bio-scraping spider defined, we need to create its complementary pipeline, which will take the image URLs scraped and convert them into saved images. We’ll use Scrapy’s [images pipeline](http://bit.ly/1sK2cys) for this job.

The `ImagesPipeline` shown in [Example 5-6](#ch05.xhtml_scrapy_images_pipeline) has two main methods, `get_media_requests`, which generates the requests for the image URLs, and `item_completed`, called after the requests have been consumed.

##### Example 5-6\. Scraping images with the image pipeline

```
import scrapy
from itemadapter import ItemAdapter
from scrapy.pipelines.images import ImagesPipeline
from scrapy.exceptions import DropItem

class NobelImagesPipeline(ImagesPipeline):

    def get_media_requests(self, item, info): 

        for image_url in item['image_urls']:
            yield scrapy.Request(image_url)

    def item_completed(self, results, item, info): 

        image_paths = [x['path'] for ok, x in results if ok] 

        if not image_paths:
            raise DropItem("Item contains no images")
        adapter = ItemAdapter(item) 
        adapter['bio_image'] = image_paths[0]

        return item
```

[![1](assets/1.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO9-1)

This takes any image URLs scraped by our *nwinners_minibio* spider and generates an HTTP request for their content.

[![2](assets/2.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO9-2)

After the image URL requests have been made, the results are delivered to the `item_completed` method.

[![3](assets/3.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO9-3)

This Python list-comprehension filters the list of result tuples (of form `[(True, Image), (False, Image) …]`) for those that were successful and stores their file paths relative to the directory specified by the `IMAGES_STORE` variable in `settings.py`.

[![4](assets/4.png)](#ch05.xhtml_co_heavyweight_scraping_with_scrapy_CO9-4)

We use a Scrapy [item adapter](https://doc.scrapy.org/en/latest/topics/items.xhtml?highlight=adapter#supporting-all-item-types), which provides a common interface for working with supported item types.

Now that we have the spider and pipeline defined, we just need to add the pipeline to our `settings.py` module and set the `IMAGES_STORE` variable to the directory we want to save the images in:

```
# nobel_winners/nobel_winners/settings.py

...
ITEM_PIPELINES = {'nobel_winners.pipelines'\
                  '.NobelImagesPipeline':300}
IMAGES_STORE = 'images'
```

Let’s run our new spider from the *nobel_winners* root directory of our project, and check its output:

```
$ scrapy crawl nwinners_minibio -o minibios.json
...
2021-12-13 17:18:05 [scrapy.core.scraper] DEBUG: Scraped from <200 https://en.wikipedia.org/wiki/C%C3%A9sar_Milstein>

{'bio_image': 'full/65ac9541c305ab4728ed889385d422a2321a117d.jpg',
 'image_urls': ['http://upload.wikimedia...
          150px-Milstein_lnp_restauraci%C3%B3n.jpg'],
 'link': 'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'mini_bio': '<p><b>César Milstein</b>, <a ...'
             'href="http://en.wikipedia.org/wiki/Order_of_the_...'
             'title="Order of the Companions of Honour">CH</a>'
             'href="http://en.wikipedia.org/wiki/Royal_Society'
             'Society">FRS</a><sup id="cite_ref-frs_2-1" class'...>
             'href="http://en.wikipedia.org/wiki/C%C3%A9sar_Mi'
             '(8 October 1927 – 24 March 2002) was an <a ...>'
             'href="http://en.wikipedia.org/wiki/Argentine" '

...
```

The spider is correctly harvesting mini bios and, using its image pipeline, photos of the Nobel winners. The image was stored in `image_urls` and successfully processed, loading the JPG file stored in the *images* directory we specified with `IMAGE_STORE` with a relative path (`full/a5f763b828006e704cb291411b8b643bfb1`
`886c.jpg`). The filename is, conveniently enough, a [SHA1 hash](https://en.wikipedia.org/wiki/Secure_Hash_Algorithm) of the image’s URL, which allows the image pipeline to check for existing images, enabling it to prevent redundant requests.

A quick listing of our images directory shows a nice array of Wikipedia Nobel Prize winner images, ready to be used in our web visualization:

```
$ (nobel_winners) tree images
images
└── full
    ├── 0512ae11141584da1262661992a1b05dfb20dd52.jpg
    ├── 092a92689118c16b15b1613751af422439df2850.jpg
    ├── 0b6a8ca56e6ff115b7d30087df9c21da09684db1.jpg
    ├── 1197aa95299a1fec983b3dbdeaeb97a1f7e545c9.jpg
    ├── 1f6fb8e9e2241733da47328291b25bd1a78fa588.jpg
    ├── 272cf1b089c7a28ea0109ad8655bc3ef1c03fb52.jpg
    ├── 28dcc7978d9d5710f0c29d6dfcf09caa7e13a1d0.jpg
    ...
```

As we’ll see in [Link to Come], we will be placing these in the *static* folder of our web app, ready to be accessed via the winner’s `bio_image` field.

With our images and biography text to hand, we’ve successfully scraped all the targets we set ourselves at the beginning of the chapter (see [Example 5-1](#ch05.xhtml_scrapy_target_JSON) and [Figure 5-1](#ch05.xhtml_scrapy_targets)). Now, it’s time for a quick summary before moving on to clean this inevitably dirty data with help from Pandas.

## Specifying Pipelines with Multiple Spiders

The pipelines enabled in `settings.py` are applied to all spiders in our Scrapy project. Often, if you have a number of spiders, you’ll want to be able to specify which pipelines are applied on a spider-by-spider basis. There are a [number of ways](http://bit.ly/28KVdWr) to achieve this, but the best I’ve seen is to use the spiders’ `custom_settings` class property to set the `ITEM_PIPELINES` dictionary instead of setting it in `settings.py`. In the case of our `nwinners_minibio` spider, this means adapting the `NWinnerSpiderBio` class like so:

```
class NWinnerSpiderBio(scrapy.Spider):
    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
      "http://en.wikipedia.org/wiki"\
      "List_of_Nobel_laureates_by_country"
    ]

    custom_settings = {
        'ITEM_PIPELINES':\
        {'nobel_winners.pipelines.NobelImagesPipeline':1}
    }

    # ...
```

Now the `NobelImagesPipeline` pipeline will only be applied while scraping the Nobel Prize winners’ biographies.

# Summary

In this chapter we produced two Scrapy spiders that managed to grab the simple statistical dataset of our Nobel Prize winners plus some biographical text (and, where available, a photograph, to add some color to the stats). Scrapy is a powerful library that takes care of everything you could need in a full-fledged scraper. Although the workflow requires more effort to implement than doing some hacking with BeautifulSoup, Scrapy has far more power and comes into its own as your scraping ambitions increase. All Scrapy spiders follow the standard recipe demonstrated here, and the workflow should become routine after you program a few.

I hope this chapter has conveyed the rather hacky, iterative nature of scraping, and some of the quiet satisfaction that can be had when producing relatively clean data from the unpromising mound of stuff so often found on the Web. The fact is that now and for the foreseeable future, the large majority of interesting data (the fuel for the art and science of data visualization) is trapped in a form that is unusable for the web-based visualizations that this book focuses on. Scraping is, in this sense, an emancipating endeavor.

The data we scraped, much of it human-edited, will certainly have some errors—from badly formatted dates to categorical anomalies to missing fields. Making that data presentable is the focus of the next Pandas-based chapters. But first, we need a little introduction to Pandas and its building block, NumPy.

^([1](#ch05.xhtml_idm45252305907280-marker)) See [the Scrapy install docs](http://doc.scrapy.org/en/latest/intro/install.xhtml) for platform-specific details.

^([2](#ch05.xhtml_idm45252304953056-marker)) There are some handy online tools for testing regexes, some of them programming-language-specific. [Pyregex](http://www.pyregex.com/) is a good Python one, with a handy cheat sheet included.

^([3](#ch05.xhtml_idm45252304566096-marker)) The author got stung by this removal.

^([4](#ch05.xhtml_idm45252304564160-marker)) See [here](http://bit.ly/1Pynkws) for an insight into Wikipedia dispute management.

^([5](#ch05.xhtml_idm45252304463568-marker)) Strictly speaking, there are edits being made continually by the Wikipedia community, but the fundamental details should be stable until the next set of prizes.

^([6](#ch05.xhtml_idm45252304432176-marker)) See [Jeff Knupp’s blog, “Everything I Know About Python”](https://www.jeffknupp.com/blog/2013/04/07/improve-your-python-yield-and-generators-explained/), for a nice rundown of Python generators and the use of `yield`.

# Chapter 6\. Introduction to NumPy

This chapter aims to introduce the Numeric Python library (NumPy) to those unacquainted. NumPy is the key building block of Pandas, the powerhouse data analysis library that we will be using in the upcoming chapters to clean and explore our recently scraped Nobel Prize dataset (see [Chapter 5](#ch05.xhtml_chapter_heavy_scraping)). A basic understanding of NumPy’s core elements and principles is important if you are to get the most out of Pandas. Therefore, the emphasis of the chapter is to provide a foundation for the upcoming introduction to Pandas.

NumPy is a Python module that allows access to very fast, multi-dimensional array manipulation, implemented by low-level libraries written in C and Fortran.^([1](#ch06.xhtml_idm45252302198112)) Python’s native performance with large quantities of data is relatively slow, but NumPy allows you to perform parallel operations on large arrays all at once, making it very fast. Given that NumPy is the chief building block of most of the heavyweight Python data-processing libraries, Pandas included, it’s hard to argue with its status as linchpin of the Python data-processing world.

In addition to Pandas, NumPy’s huge ecosystem includes Science Python (SciPy), which supplements NumPy with hardcore science and engineering modules; Scikit-learn, which adds a host of modern machine-learning algorithms in such domains as classification and feature extraction; and many other specialized libraries that use NumPy’s multidimensional arrays as their primary data objects. In this sense, basic NumPy mastery can massively extend your Python range in the data-processing realm.

The key to understanding NumPy is its arrays. If you understand how these work and how to manipulate them, then a lot of other stuff should follow painlessly.^([2](#ch06.xhtml_idm45252302196624)) The next few sections will cover basic array manipulation with a few examples of NumPy in action, setting the scene for the introduction of Panda’s datasets in [Chapter 7](#ch07.xhtml_chapter_intro_to_pandas).

# The NumPy Array

Everything in NumPy is built around its homogeneous, multidimensional `ndarray` object. Operations on these arrays are performed using very fast, compiled libraries, allowing NumPy to massively outperform native Python. Among other things you can perform standard arithmetic on these arrays, much as you would a Python `int` or `float`.^([3](#ch06.xhtml_idm45252302192032)) In the following code, a whole array is added to itself as easily and as quickly as adding two integers:

```
import numpy as np 

a = np.array([1, 2, 3]) 
a + a
# output array([2, 4, 6])
```

[![1](assets/1.png)](#ch06.xhtml_co_introduction_to_numpy_CO1-1)

The standard way to use the NumPy library and much preferred to `"from numpy import *"`.^([4](#ch06.xhtml_idm45252302125536))

[![2](assets/2.png)](#ch06.xhtml_co_introduction_to_numpy_CO1-2)

Automatically converts a Python list of numbers.

Behind the scenes, NumPy can leverage the massively parallel computation available to modern CPUs allowing, for example, large matrices (2D arrays) to be crunched in acceptable times.

The key properties of the NumPy `ndarray` are its number of dimensions (`ndim`), shape (`shape`), and numeric type (`dtype`). The same array of numbers can be reshaped in place, which will sometimes involve changing the array’s number of dimensions. Let’s demonstrate some reshaping with a little eight-member array. We’ll use a `print_array_details` method to output the key array properties:

```
def print_array_details(a):
    print('Dimensions: %d, shape: %s, dtype: %s'\
        %(a.ndim, a.shape, a.dtype))
```

First we’ll create our one-dimensional array. As the printed details show, by default this has a 64-bit integer numeric type (`int64`):

```
In [1]: a = np.array([1, 2, 3, 4, 5, 6, 7, 8])

In [2]: a
Out[2]: array([1, 2, 3, 4, 5, 6, 7, 8])

In [3]: print_array_details(a)
Dimensions: 1, shape: (8,), dtype: int64
```

Using the `reshape` method, we can change the shape and number of dimensions of `a`. Let’s reshape `a` into a two-dimensional array composed of two four-member arrays:

```
In [4]: a = a.reshape([2, 4])
In [5]: a
Out[5]:
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])

In [6]: print_array_details(a)
Dimensions: 2, shape: (2, 4), dtype: int64
```

An eight-member array can also be reshaped into a three-dimensional array:

```
In [7]: a = a.reshape([2, 2, 2])

In [8]: a
Out[8]:
array([[[1, 2],
        [3, 4]],

       [[5, 6],
        [7, 8]]])

In [9]: print_array_details(a)
Dimensions: 3, shape: (2, 2, 2), dtype: int64
```

The shape and numeric type can be specified on creation of the array or later. The easiest way to change an array’s numeric type is by using the `astype` method to make a resized copy of the original with the new type.^([5](#ch06.xhtml_idm45252301811232))

```
In [0]: x = np.array([[1, 2, 3], [4, 5, 6]], np.int32) 
In [1]: x.shape
Out[1]: (2, 3)
In [2]: x.shape = (6,)
In [3]: x
Out[3]: array([1, 2, 3, 4, 5, 6], dtype=int32)
In [4]  x = x.astype('int64')
In [5]: x.dtype
Out[5]: dtype('int64')
```

[![1](assets/1.png)](#ch06.xhtml_co_introduction_to_numpy_CO2-1)

The array will convert a nested list of numbers into a suitably shaped multidimensional form.

## Creating Arrays

As well as creating arrays with lists of numbers, NumPy provides some utility functions to create arrays with a specific shape. `zeros` and `ones` are the most common functions used, creating prefilled arrays. Here’s a couple of examples. Note that the default `dtype` of these methods is a 64-bit float (`float64`):

```
In [32]: a = np.zeros([2,3])
In [33]: a
Out[33]:
array([[ 0.,  0.,  0.],
       [ 0.,  0.,  0.]])

In [34]: a.dtype
Out[34]: dtype('float64')

In [35]: np.ones([2, 3])
Out[35]:
array([[ 1.,  1.,  1.],
       [ 1.,  1.,  1.]])
```

The faster `empty` method just takes a memory block without the fill overhead, leaving the initialization up to you (use with caution):

```
empty_array = np.empty((2,3)) # create an uninitialized array

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

Another useful utility function is `random`, found along with some useful siblings in NumPy’s `random` module. This creates a shaped random array:

```
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,  0.94934859,  0.98379541], 
       [ 0.10407003,  0.35752882,  0.62971186]])
```

[![1](assets/1.png)](#ch06.xhtml_co_introduction_to_numpy_CO3-1)

A 2×3 array of random numbers within the range 0 `<=` x < 1.

The handy `linspace` creates a specified number of evenly spaced samples over a set interval. `arange` is similar but uses a step-size argument.

```
np.linspace(2, 10, 5) # 5 numbers in range 2-10
Out: array([2., 4.,6., 8., 10.]) 

np.arange(2, 10, 2) # from 2 to 10 (exlusive) with step-size 2.
Out: array([2, 4, 6, 8])
```

Note that unlike `arange`, `linspace` is inclusive of the upper value and that the array’s datatype is the default `float64`.

## Array Indexing and Slicing

One-dimensional arrays are indexed and sliced much as Python lists:

```
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # Out: 3
a[3:5] # Out: array([4, 5])
# every second item from 0-4 set to 0
a[:4:2] = 0 # Out: array([0, 2, 0, 4, 5, 6])
a[::-1] # Out: array([6, 5, 4, 0, 2, 0]), reversed
```

Indexing multidimensional arrays is similar to the *1-D* form. Each dimension has its own indexing/slicing operation and these are specified in a comma-separated tuple.^([6](#ch06.xhtml_idm45252301138720)) [Figure 6-1](#ch06.xhtml_numpy_indexing) shows how this works.

![dvpj 0701](assets/dvpj_0701.png)

###### Figure 6-1\. Multidimensional indexing with NumPy

Note that if the number of objects in the selection tuple is less than the number of dimensions, the remaining dimensions are assumed to be fully selected (:). Ellipsis can also be used as a shorthand for full selection of all indices, expanding to the required number of : objects. We will use a three-dimensional array to demonstrate:

```
a = np.arange(8)
a.shape = (2, 2, 2)
a
Out:
array([[[0, 1],
        [2, 3]],

       [[4, 5],
        [6, 7]]])
```

NumPy has a handy `array_equal` method which compares arrays by shape and elements. We can use it to show the equivalence of the following array selections, taking the second sub-array of axis 0:

```
a1 = a[1]
a1
Out:
array([[4, 5],
       [6, 7]])
```

Testing for equivalence:

```
np.array_equal(a1, a[1,:])
Out: True

np.array_equal(a1, a[1,:,:])
Out: True
# Taking the first element of the sub-arrays
# array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

## A Few Basic Operations

One of the really cool things about NumPy arrays is that you can perform basic (and not so basic) math operations in much the same way that you would with normal numeric variables. [Figure 6-2](#ch06.xhtml_numpy_maths) shows the use of some overloaded arithmetic operators on a two-dimensional array. The simple mathematical operations are applied to all members of the array. Note that where the array is divided by a floating-point value (2.0), the result is automatically converted to a float type (`float64`). Being able to manipulate arrays as easily as single numbers is a huge strength of NumPy and a large part of its expressive power.

![dvpj 0702](assets/dvpj_0702.png)

###### Figure 6-2\. A few basic math operations on a two-dimensional NumPy array

Boolean operators work in a similar way to the arithmetic ones. As we’ll see in the next chapter, this is a very useful way to create the boolean masks often used in Pandas. Here’s a little example:

```
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
               , dtype=bool)
```

Arrays also have a number of useful methods, a selection of which is demonstrated in [Example 6-1](#ch06.xhtml_numpy_array_methods). You can get a comprehensive rundown in [the official NumPy docs](http://docs.scipy.org/doc/numpy/reference/arrays.ndarray.xhtml).

##### Example 6-1\. Some array methods

```
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
#        [4, 5, 6, 7]])

a.min(axis=1)
# array([0, 4])
a.sum(axis=0)
# array([4, 6, 8, 10])
a.mean(axis=1) 
# array([ 1.5, 5.5 ])
a.std(axis=1) 
# array([ 1.11803399,  1.11803399])
```

[![1](assets/1.png)](#ch06.xhtml_co_introduction_to_numpy_CO4-1)

Average along second axis.

[![2](assets/2.png)](#ch06.xhtml_co_introduction_to_numpy_CO4-3)

The standard deviation of [0, 1, 2, 3],…

There are also a large number of built-in array functions. [Example 6-2](#ch06.xhtml_numpy_maths2) demonstrates a selection of these, and you will find a comprehensive list of NumPy’s built-in mathematical routines [at the official NumPy site](http://docs.scipy.org/doc/numpy/reference/routines.math.xhtml).

##### Example 6-2\. Some NumPy array math functions

```
# Trigonometric functions
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # radians to degrees
# Out: array([ 180., 90., 45., 30.,])

sin_a = np.sin(a)
# Out: array([  1.22464680e-16,   1.00000000e+00, 
                7.07106781e-01,   5.00000000e-01])
# Rounding
np.round(sin_a, 7) # round to 7 decimal places
# Out: array([ 0.,  1.,  0.7071068,  0.5 ])

# Sums, products, differences
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
#        [4, 5, 6, 7]])

np.cumsum(a, axis=1) # cumulative sum along second axis
# array([[ 0,  1,  3,  6],
#        [ 4,  9, 15, 22]])

np.cumsum(a) # without axis argument, array is flattened
# array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

[![1](assets/1.png)](#ch06.xhtml_co_introduction_to_numpy_CO5-1)

Note the floating-point rounding error for sin(pi).

# Creating Array Functions

Whether you’re using Pandas or one of the many Python data-processing libraries, such as Scipy, scikit-learn, or PyTorch, chances are the core data structure being used is the NumPy `array`. The ability to craft little `array` processing functions is therefore a great addition to your data-processing toolkit and the data visualization toolchain. Often a short Internet search will turn up a community solution, but there’s a lot of satisfaction to be gained from crafting your own, besides being a great way to learn. Let’s see how we can harness the NumPy `array` to calculate a [moving average](https://en.wikipedia.org/wiki/Moving_average). A moving average is a series of averages based on a moving window of the last *n* values, where *n* is variable, also known as a *moving mean* or *rolling mean*.

## Calculating a Moving Average

[Example 6-3](#ch06.xhtml_numpy_moving_average) shows the few lines needed to calculate a moving average on a one-dimensional NumPy `array`.^([7](#ch06.xhtml_idm45252300584992)) As you can see, it’s nice and concise, but there’s a fair amount going on in those few lines. Let’s break it down a bit.

##### Example 6-3\. A moving average with NumPy

```
def moving_average(a, n=3):
    ret = np.cumsum(a, dtype=float)
    ret[n:] = ret[n:] - ret[:-n]
    return ret[n - 1:] / n
```

The function receives an `array` *a* and number *n* specifying the size of the moving window.

We first calculate the cumulative sum of the array using NumPy’s built-in method.

```
a = np.arange(6)
# array([0, 1, 2, 3, 4, 5])
csum = np.cumsum(a)
csum
Out: array([0, 1, 3, 6, 10, 15])
```

Starting at the *n*th index of the cumulative sum `array`, we subtract the *i*–*n*th value for all *i*, which means *i* now has the sum of the last *n* values of *a*, inclusive. Here’s an example with a window of size three:

```
# a = array([0, 1, 2, 3, 4 , 5])
# csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
# csum = array([0, 1, 3, 6, 9, 12])
```

Comparing the array `a` with the final array `csum`, index 5 is now the sum of the window [3, 4, 5].

Because a moving average only makes sense for index (*n*–1) onward, it only remains to return these values, divided by the window size *n* to give the average.

The `moving_average` function takes a bit of time to get but is a good example of the concision and expressiveness that can be achieved with NumPy arrays and `array` slicing. You could easily write the function in vanilla Python, but it would likely be a fair bit more involved and, crucially, be much slower for arrays of significant size.

Putting the function to work:

```
a = np.arange(10)
moving_average(a, 4)
Out[98]: array([ 1.5,  2.5,  3.5,  4.5,  5.5,  6.5,  7.5])
```

# Summary

This chapter laid the foundations of NumPy, focusing on its building block, the NumPy array or `ndarray`. Being proficient with NumPy is a core skill for any Pythonista working with data. It underpins most of Python’s hardcore data-processing stack, so for this reason alone, you should be comfortable with its array manipulations.

Being comfortable with NumPy will make Pandas work that much easier and open up the rich NumPy ecosystem of scientific, engineering, machine learning, and statistical algorithmics to your Pandas workflow. Although Pandas hides its NumPy arrays behind data containers such as its `DataFrame` and `Series`, which are adapted to deal with heterogeneous data, these containers behave for the most part like NumPy arrays and will generally do the right thing when asked. Knowing that `ndarray`s are at its core also helps when you are trying to frame problems for Pandas—ultimately the requested data manipulation has to play nicely with NumPy. Now that we’ve got its building blocks in place, let’s see how Pandas extends the homogeneous NumPy array into the realm of heterogeneous data, where much of data visualization work takes place.

^([1](#ch06.xhtml_idm45252302198112-marker)) Python’s scripted ease of use comes at the cost of raw speed. By wrapping fast, low-level libraries, initiatives like NumPy aim for simple, cruft-free programming and blinding performance.

^([2](#ch06.xhtml_idm45252302196624-marker)) NumPy is used to implement some very advanced math, so don’t expect to understand everything you see online—just the building blocks.

^([3](#ch06.xhtml_idm45252302192032-marker)) This assumes the arrays meet shape and type constraints.

^([4](#ch06.xhtml_idm45252302125536-marker)) Importing all module variables into your namespace using `*` is almost always a bad idea.

^([5](#ch06.xhtml_idm45252301811232-marker)) A more memory-efficient and performant way involves manipulating the array’s view, but it does involve some extra steps. See [this Stack Overflow article](http://stackoverflow.com/questions/4389517/in-place-type-conversion-of-a-numpy-array) for some examples and a discussion of the pros and cons.

^([6](#ch06.xhtml_idm45252301138720-marker)) There is a shorthand dot notation (e.g., `[..1:3]`) to select all indices.

^([7](#ch06.xhtml_idm45252300584992-marker)) NumPy has a `convolve` method, which is the easiest way to calculate a simple moving average but less instructive. Also, Pandas has a number of specialized methods for this.

# Chapter 7\. Introduction to Pandas

Pandas is a key element in our dataviz toolchain, as we will use it for both cleaning and exploring our recently scraped dataset (see [Chapter 5](#ch05.xhtml_chapter_heavy_scraping)). The last chapter introduced NumPy, the Python array processing library that is the foundation of Pandas. Before we move on to applying Pandas, this chapter will introduce its key concepts and show how it interacts with existing data files and database tables. The rest of your Pandas learning will be on the job over the next couple of chapters.

# Why Pandas Is Tailor-Made for Dataviz

Take any dataviz, whether web-based or in print, and chances are that the data visualized was at one point stored in row-columnar form in a spreadsheet like Excel, a CSV file, or HDF5\. There are certainly visualizations, like network graphs, for which row-columnar data is not the best form, but they are in the minority. Pandas is tailor-made to manipulate row-columnar data tables with its core datatype, the `DataFrame`, which is best thought of as a very fast, programmatic spreadsheet.

# Why Pandas Was Developed

First revealed by Wes Kinney in 2008, Pandas was built to solve a particular problem—namely, that while Python was great for manipulating data, munging it, and preparing it, it was weak in the area of data analysis and modeling, certainly compared with big hitters like R.

Pandas is designed to work with heterogeneous data like that found in row-columnar spreadsheets, but cleverly manages to leverage some of the speed of Python’s NumPy, originally intended for the sort of homogeneous numeric arrays used by mathematicians, physicists, computer graphics, and the like. Combined with the IPython interpreter-on-steroids and the Matplotlib plotting library (and family), Pandas represents a first-class interactive data analysis tool. Because it’s part of the NumPy ecosystem, its data modeling is easily enhanced by such libraries as SciPy, Statsmodel, and Scikit-learn, to name but a few.

# Heterogeneous Data and Categorizing Measurements

I’ll cover the core concepts of Pandas in the next section, focusing on the `DataFrame` and how to get your data into and out of it via the common datastores, CSV files and SQL databases. But first let’s take a little diversion to consider what we really mean by the heterogeneous datasets that Pandas was designed to work with and that are the mainstay of data visualizers.

Chances are that a visualization, maybe a bar chart or line graph used to illustrate an article or a modern web dashboard, presents the results of measurements in the real world, the price of commodities as they change over time, changes in rainfall over a year, voting intentions by ethnic group, and so forth. These measurements can be broadly broken into two groups, numerical and categorical. Numerical values can be divided into interval and ratio scales, and categorical values can in turn be divided into nominal and ordinal measurements. This gives four broad categories of observation available to the data visualizer.

Let’s take a set of tweets as an example in order to draw out these measurement categories. Each tweet has various data fields:

```
{
  "text": "#Python and #JavaScript sitting in a tree...", 
  "id": 2103303030333004303, 
  "favorited": true, 
  "filter_level":"medium", 
  "created_at": "Wed Mar 23 14:07:43 +0000 2015", 
  "retweet_count":23, 
  "coordinates":[-97.5, 45.3] 
  ...
}
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO1-1)

The `text` and `id` fields are unique indicators. The former might contain categorical information (e.g., the category of tweets containing the #Python hashtag), and the latter might be used to create a category (e.g., the set of all users retweeting this tweet), but they are not per se visualizable fields.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO1-3)

`favorited` is Boolean, categorical information, dividing the tweets into two sets. This would count as a *nominal* category, as it can be counted but not ordered.

[![3](assets/3.png)](#ch07.xhtml_co_introduction_to_pandas_CO1-4)

`filter_level` is also categorical information, but it is ordinal. There is an order, low→medium→high, to the filter levels.

[![4](assets/4.png)](#ch07.xhtml_co_introduction_to_pandas_CO1-5)

The `created_at` field is a timestamp, a numerical value on an interval scale. We would probably want to order the tweets on this scale, something Pandas does automatically, and then maybe box into broader intervals, say by the day or week. Again, Pandas makes this trivial.

[![5](assets/5.png)](#ch07.xhtml_co_introduction_to_pandas_CO1-6)

`retweet_count` is likewise on a numerical scale, but it is a ratio one. A ratio scale, as opposed to an interval scale, has a meaningful concept of zero—in this case, no retweets. Our `created_at` timestamp, on the other hand, can have an arbitrary baseline (e.g., unix-time or Gregorian year 0), much in the same way as temperature scales, with 0 degrees Celsius being the same as 173 degrees Kelvin.

[![6](assets/6.png)](#ch07.xhtml_co_introduction_to_pandas_CO1-7)

`coordinates`, if available, has two numerical scales for longitude and latitude. Whereas longitude is taken arbitrarily from the Greenwich Meridian, a historical artifact of the British Empire, the line of latitude from the equator is nonarbitrary in as much as the earth’s pole disambiguates. Both are interval scales, though, as it doesn’t make much sense to speak of ratios of degrees.

So a small subset of our humble tweet’s fields contains heterogeneous information covering all the generally accepted divisions of measurement. Whereas the NumPy array is generally used for homogeneous, numerical number crunching, Pandas is designed to deal with categorical data, time series, and items that reflect the heterogeneous nature of real-world data. This makes it a great fit for the data visualization.

Now that we know the type of data Pandas is designed to deal with, let’s look at the data structures it uses.

# The DataFrame

The first step in a Pandas session is usually to load some data into a `DataFrame`. We’ll cover the various ways we can do this in a later section. For now, let’s read our *nobel_winners.json* JSON data from a file. `read_json` returns a `DataFrame`, parsed from the JSON file specified. By convention, `DataFrame` variables start with `df`:

```
import pandas as pd

df = pd.read_json('data/nobel_winners.json')
```

With our `DataFrame` in hand, let’s inspect its content. A quick way to get the row-columnar structure of the `DataFrame` is to use its `head` method to show (by default) the top five items. [Figure 7-1](#ch07.xhtml_pandas_dataframe) shows the output from an IPython (or [Jupyter](http://jupyter.org/)) Notebook, with key elements of the `DataFrame` highlighted.

![dvpj 0801](assets/dvpj_0801.png)

###### Figure 7-1\. The key elements of a Pandas DataFrame

## Indices

The `DataFrame`’s columns are indexed by a `columns` property, which is a Pandas `index` instance. Let’s select the columns in [Figure 7-1](#ch07.xhtml_pandas_dataframe):

```
In [0]: df.columns
Out[0]: Index(['born_in', 'category', ... ], dtype='object')
```

Initially, Pandas rows have a single numeric index (Pandas can handle multiple indexes if necessary) that can be accessed by the `index` property. This is a memory-saving [RangeIndex](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.RangeIndex.xhtml) by default:

```
In [1]: df.index
Out[1]: RangeIndex(start=0, stop=1052, step=1)
```

As well as integers, row indices can be strings, `DatetimeIndice`s, or `PeriodIndice`s for time-based data, and so on. Often, to aid selections, a column of the `DataFrame` will be set to the index via the `set_index` method. In the following code, we first use the `set_index` method to set our Nobel `DataFrame`’s index to the name column and then use the `loc` method to select a row by the index label (`name` in this case):

```
In [2] df = df.set_index('name') 
In [3] df.loc['Albert Einstein'] 
Out[3]:
                born_in category      country date_of_birth date_of_death  \
name
Albert Einstein          Physics  Switzerland    1879-03-14    1955-04-18
Albert Einstein          Physics      Germany    1879-03-14    1955-04-18
[...]

df = df.reset_index() 
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO2-1)

Set the index to the name column.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO2-2)

You can now select a row by the `name` label.

[![3](assets/3.png)](#ch07.xhtml_co_introduction_to_pandas_CO2-3)

Return the index to original integer-based state.

## Rows and Columns

The rows and columns of a `DataFrame` are stored as [Pandas `Series`](http://bit.ly/1UT76Cl), a heterogeneous counterpart to NumPy’s array. These are essentially a labeled one-dimensional array that can contain any datatype from integers, strings, and floats to Python objects and lists.

There are two ways to select a row from the `DataFrame`. We’ve seen the `loc` method, which selects by label. There’s also an `iloc` method, which selects by position. So to select the row in [Figure 7-1](#ch07.xhtml_pandas_dataframe), we grab row number two:

```
In [4] df.iloc[2]
Out[4]:
name                                              Vladimir Prelog *
born_in                                      Bosnia and Herzegovina
category                                                  Chemistry
country
date_of_birth                                         July 23, 1906
...
year                                                           1975
Name: 2, dtype: object
```

You can grab a column of your `DataFrame` using dot notation^([1](#ch07.xhtml_idm45252299822656)) or conventional array access by keyword string. This returns a Pandas `Series` with all the column fields with their `DataFrame` indices preserved:

```
In [9] gender_col = df.gender # or df['gender']
In [10] type(gender_col)
Out[10] pandas.core.series.Series
In [11] gender_col.head() # grab the Series' first five items
Out[11]:
0    male #index, object
1    male
2    male
3    None
4    male
Name: gender, dtype: object
```

## Selecting Groups

There are various ways we can select groups (or subsets of rows) of our `DataFrame`. Often we want to select all rows with a specific column value (e.g., all rows with category Physics). One way to do this is to use the `DataFrame`’s `groupby` method to group a column (or list of columns) and then use the `get_group` method to select the required group. Let’s use these two methods to select all Nobel Physics Prize winners:

```
cat_groups = df.groupby('category')
cat_groups
#Out[-] <pandas.core.groupby.generic.DataFrameGroupBy object ...>

cat_groups.groups.keys()
#Out[-]: dict_keys(['', 'Chemistry', 'Economics', 'Literature',\
#                  'Peace', 'Physics', 'Physiology or Medicine'])
 ...

In [14] phy_group = cat_groups.get_group('Physics')
In [15] phy_group.head()
Out[15]:
                 name born_in category  country    date_of_birth  \
13   François Englert          Physics  Belgium  6 November 1932
19         Niels Bohr          Physics  Denmark   7 October 1885
23  Ben Roy Mottelson          Physics  Denmark     July 9, 1926
24          Aage Bohr          Physics  Denmark     19 June 1922
47     Alfred Kastler          Physics   France       3 May 1902
...
```

Another way to select row subsets is to use a Boolean mask to create a new `DataFrame`. You can apply Boolean operators to all rows in a `DataFrame` in much the same way as you can to all members of a NumPy array:

```
In [16] df.category == 'Physics'
Out[16]:
0     False
1     False
...
1047   True
...
```

The resulting Boolean mask can then be applied to the original `DataFrame` to select a subset of its rows:

```
In [17]: df[df.category == 'Physics']
Out[17]:
                          name    born_in category    country  \
13            François Englert             Physics    Belgium
19                  Niels Bohr             Physics    Denmark
23           Ben Roy Mottelson             Physics    Denmark
24                   Aage Bohr             Physics    Denmark
...
1047          Brian P. Schmidt             Physics  Australia   ...
```

We’ll cover a lot more examples of data selections in the coming chapters. For now, let’s see how we create `DataFrame`s from existing data and how to save the results of our data frame manipulations.

# Creating and Saving DataFrames

The easiest way to create a `DataFrame` is to use a Python dictionary. It’s also a way you won’t be using very often, as you will likely be accessing your data from files or databases. Nevertheless, it has its use cases.

By default, we specify the columns separately, in the following example creating three rows with name and category columns.

```
df = pd.DataFrame({
     'name': ['Albert Einstein', 'Marie Curie',\
     'William Faulkner'],
     'category': ['Physics', 'Chemistry', 'Literature']
     })
```

We can use the `from_dict` method to allow us to use our preferred record-based object arrays. `from_dict` has an `orient` argument to allow us to specify record-like data, but Pandas is smart enough to work out the data form:

```
df = pd.DataFrame.from_dict([ 
     {'name': 'Albert Einstein', 'category':'Physics'},
     {'name': 'Marie Curie', 'category':'Chemistry'},
     {'name': 'William Faulkner', 'category':'Literature'}
    ])
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO3-1)

Here we pass in an array of objects, each corresponding to a row in our `DataFrame`.

The methods just shown produce an identical `DataFrame`:

```
df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
2  William Faulkner  Literature
```

As mentioned, you probably won’t be creating `DataFrame`s from Python containers directly. Instead, you will probably use one of the Pandas data reading methods.

Pandas has an impressive array of `read_[format]`/`to_[format]` methods, covering most conceivable data-loading use cases, from CSV through binary HDF5 to SQL databases. We’ll cover the subset most relevant to dataviz work. For a full list, see [the Pandas documentation](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml).

Note that by default Pandas will try to convert the loaded data sensibly. The `convert_axes` (try to convert the axes to the proper `dtype`s), `dtype` (guess datatype), and `convert_dates` arguments to the read methods are all `True` by default. See [here](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.xhtml#reading-json) for an example of the available options, in this case for reading `JSON` files into a `DataFrame`.

Let’s cover file-based `DataFrame`s first, then see how to interact with (No)SQL databases.

## JSON

Loading data from our preferred JSON format is trivial in Pandas:

```
df = pd.read_json('file.json')
```

There are various forms the JSON file can take, specified by an optional `orient` argument, one of [`split`, `records`, `index`, `columns`, `values`]. An array of records, our standard form, will be detected:

```
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

The default for a JSON object is `columns`, in the form:

```
{"name":{"0":"Albert Einstein","1":"Marie Curie" ... },
"category":{"1","Physics","2":"Chemistry" ... }}
```

As discussed, for web-based visualization work, particularly D3, record-based JSON is the most common way of passing row-columnar data to the browser.

###### Note

Note that you will need valid JSON files to work with Pandas because the `read_json` method and Python JSON parsers in general tend to be fairly unforgiving, and exceptions not as informative as they might be.^([2](#ch07.xhtml_idm45252299052128)) A common JSON error is failing to enclose keys in double-quote marks or using single quotes where double quotes are expected. The latter is particularly common for those coming from languages where single- and double-string quotes are essentially interchangeable and one reason why you should never build JSON documents yourself—always use an official or well-respected library.

There are various ways to store `DataFrame`s in JSON, but the format that will play most nicely with any dataviz work is the array of records. This is the most common form of D3 data and the one I recommend outputting from Pandas.^([3](#ch07.xhtml_idm45252299019104)). Writing a `DataFrame` as records to JSON is then simply a case of specifying the `orient` field in the `to_json` method.

```
df = pd.read_json('data.json')
# ... Perform data-cleaning operations
json = df.to_json('data_cleaned.json', orient='records') 
Out:
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO4-1)

Override the default save to store the JSON as dataviz-friendly records.

We also have the parameters `date_format`(*epoch* timestamp, *iso* for ISO8601, etc.), `double_precision`, and `default_handler` to call if the object cannot be converted into JSON using Pandas’ parser. Check [the Pandas documentation](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#json) for more details.

## CSV

As befits Pandas’ data-table ethos, its handling of CSV files is sophisticated enough to cope with pretty much all conceivable data. Conventional CSV files, which is the large majority, will load without parameters.

```
# data.csv:
# name,category
# "Albert Einstein",Physics
# "Marie Curie",Chemistry

df = pd.read_csv('data.csv')
df
Out:
              name   category
0  Albert Einstein    Physics
1      Marie Curie  Chemistry
```

But there is a lot of CSV type data out there that is not comma-separated or that uses idiosyncratic quoting for strings containing spaces or special characters. In this case, we can specify any non-standard elements in our read request. We’ll use Python’s handy `StringIO` module to emulate reading from a file:^([4](#ch07.xhtml_idm45252298874848))

```
from io import StringIO

data = "  `Albert Einstein`| Physics \n`Marie Curie`|  Chemistry"

df = pd.read_csv(StringIO(data),
   sep='|', 
   names=['name', 'category'], 
   skipinitialspace=True, quotechar="`")

df
Out:
              name   category
0  Albert Einstein   Physics
1      Marie Curie  Chemistry
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO5-1)

The fields are pipe-separated, not the default comma-separated.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO5-2)

Here we provide the missing column headers.

We have the same degree of flexibility when saving CSV files, here setting the encoding to Unicode utf-8.

```
df.to_csv('data.csv', encoding='utf-8')
```

For full coverage of the CSV options, see [here](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#csv-text-files).

## Excel Files

Pandas uses Python’s xlrd module to read Excel 2003 (*.xls*) and the `openpyxl` module to read Excel 2007+ (*.xlsx*) files. The latter is an optional dependency which will need installing:

```
$ pip install openpyxl
```

Excel documents have multiple named sheets, each of which can be passed to a `DataFrame`. There are two ways to read a datasheet into a `DataFrame`. The first is by creating and then parsing an `ExcelFile` object.

```
dfs = {}
xls = pd.ExcelFile('data/nobel_winners.xlsx') # load Excel file
dfs['WSheet1'] = xls.parse('WinnersSheet1', na_values=['NA']) 
dfs['WSheet2'] = xls.parse('WinnersSheet2',
    index_col=1, 
    na_values=['-'], 
    skiprows=3 
    )
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO6-1)

Grab a sheet by name and save to a dictionary.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO6-2)

Specify the column, by position, to use as `DataFrame`’s row labels.

[![3](assets/3.png)](#ch07.xhtml_co_introduction_to_pandas_CO6-3)

A list of additional strings to recognize as NaN.

[![4](assets/4.png)](#ch07.xhtml_co_introduction_to_pandas_CO6-4)

The number of rows (e.g., metadata) to skip before processing.

Alternatively you can use the `read_excel` method, which is a convenience method for loading multiple spreadsheets.

```
dfs = pd.read_excel('data/nobel_winners.xlsx', ['WinnersSheet1','WinnersSheet2'],
                      index_col=None, na_values=['NA'])
```

Let’s check the content of the second Excel sheet using the resulting `DataFrame`:

```
In: dfs['WinnersSheet2'].head()
Out:
     category             nationality  year                name     sex
0       Peace                American  1906  Theodore Roosevelt    male
1  Literature           South African  1991     Nadine Gordimer  female
2   Chemistry  Bosnia and Herzegovina  1975     Vladamir Prelog    male
```

The only reason not to use `read_excel` is if you need different arguments for reading each Excel sheet.

You can specify sheets by index or name using the second (`sheetname`) parameter. `sheetname` can be a single name-string or index (beginning at 0) or a mixed list. By default `sheetname` is `0`, returning the first sheet. [Example 7-1](#ch07.xhtml_excel_loads) shows some variations. Setting `sheetname` to `None` returns a sheetname-keyed dictionary of `DataFrame`s.

##### Example 7-1\. Loading Excel sheets

```
# return the first datasheet
df = pd.read_excel('nobel_winners.xls')

# return a named sheet
df = pd.read_excel('nobel_winners.xls', 'WSheet3')

# first sheet and sheet named 'WSheet3'
df = pd.read_excel('nobel_winners.xls', [0, 'WSheet3'])

# all sheets loaded into a name-keyed dictionary
dfs = pd.read_excel('nobel_winners.xls', sheetname=None)
```

The `parse_cols` parameter lets you select the sheet columns to be parsed. Setting `parse_cols` to an integer value selects all columns up to that ordinal. Setting `parse_cols` to a list of integers allows you to select specific columns.

```
# parse up to the fifth column
pd.read_excel('nobel_winners.xls', 'WSheet1', parse_cols=4)

# parse the second and fourth columns
pd.read_excel('nobel_winners.xls', 'WSheet1', parse_cols=[1, 3])
```

For more information on `read_excel`, see [here](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#reading-excel-files).

You can save a `DataFrame` to the sheet of an Excel file with the `to_excel` method, giving the Excel filename and a sheetname, `'nobel_winners'` and `'WSheet1'`, respectively, in this example:

```
df.to_excel('nobel_winners.xlsx', sheet_name='WSheet1')
```

There are various options similar to `to_csv` and covered [here](https://pandas.pydata.org/pandas-docs/dev/reference/api/pandas.DataFrame.to_excel.xhtml). Because Pandas `Panel`s and Excel files can store multiple `DataFrame`s, there is a `Panel` `to_excel` method to write all its `DataFrame`s to an Excel file.

If you need to select multiple `DataFrame`s to write to a shared Excel file, you can use an `ExcelWriter` object.

```
with pd.ExcelWriter('nobel_winners.xlsx') as writer:
    df1.to_excel(writer, sheet_name='WSheet1')
    df2.to_excel(writer, sheet_name='WSheet2')
```

## SQL

If available, and I’d highly recommend that it is, Pandas uses Python’s `SQLAlchemy` module to do the database abstraction; otherwise, there is an `sqlite` fallback using Python’s standard database library. If using `SQLAlchemy`, you’ll also need the driver library for your database.

The easiest way to load a database table or the results of an SQL query is with the `read_sql` method. Let’s use our preferred sqlite database and read its winners’ table into a `DataFrame`:

```
import sqlalchemy

engine = sqlalchemy.create_engine(
                'sqlite:///data/nobel_winners.db') 
df = pd.read_sql('winners', engine) 
df
Out:
     index                category    country date_of_birth
0     4                   Peace    Belgium    1829-07-26
...
                      name                          place_of_birth
0    Auguste Beernaert  Ostend ,  Netherlands  (now  Belgium )
...
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO7-1)

Here, we use an existing Sqlite (file-based) database. SQLAlchemy can create engines for all the commonly used database, for example *mysql://USER:PASSWORD@localhost/db*.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO7-2)

Read the contents of the `'nobel_winners'` SQL table into a `DataFrame`.

`read_sql` is a convenience wrapper around the `read_sql_table` and `read_sql_query` methods and will do the right thing depending on its first argument.

Writing `DataFrame`s to an SQL database is simple enough. Using the engine we just created we can add a copy of the winners’ table to our Sqlite database:

```
# save DataFrame df to nobel_winners SQL table
df.to_sql('winners_copy', engine, if_exists='replace')
```

If you encounter errors due to packet-size limitations, the `chunksize` parameter can set the number of rows to be written at a time.

```
# write 500 rows at a time
df.to_sql('winners_copy', engine, chunksize=500)
```

Pandas will do the sensible thing and try to map your data to a suitable SQL type, inferring the datatype of objects. If necessary, the default type can be overridden in the load call:

```
from sqlalchemy.types import String
df.to_sql('winners_copy', engine, dtype={'year': String}) 
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO8-1)

Override Pandas’ inference, and specify year as a `String` column.

Further details of Pandas-SQL interaction can be found [in the Pandas documentation](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#sql-queries).

## MongoDB

For dataviz work, there’s a lot to be said for the convenience of document-based NoSQL databases like MongoDB. In MongoDB’s case, things are even better, as it uses a binary form of JSON for its datastore—namely BSON, short for binary JSON. Since JSON is our data glue of choice, as it connects our web dataviz with its backend server, there’s a good reason to consider storing your datasets in Mongo. It also plays nicely with Pandas.

As we’ve seen, Pandas `DataFrame`s convert nicely to and from JSON format, so getting a Mongo document collection into a Pandas `DataFrame` is a pretty easy affair:

```
import pandas as pd
from pymongo import MongoClient

client = MongoClient() 

db = client.nobel_prize 
cursor = db.winners.find() 
df = pd.DataFrame(list(cursor)) 
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO9-1)

Create a Mongo client, using the default host and ports.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO9-2)

Get the `nobel_prize` database.

[![3](assets/3.png)](#ch07.xhtml_co_introduction_to_pandas_CO9-3)

Find all documents in the `winner` collection.

[![4](assets/4.png)](#ch07.xhtml_co_introduction_to_pandas_CO9-4)

Load all documents from the cursor into a list and use to create a `DataFrame`.

It’s just as easy to insert a `DataFrame`’s records into a MongoDB database. Here, we use the `get_mongo_database` method we defined in [Example 2-5](#ch02.xhtml_data_get_mongo) to get our `nobel_prize` database and save the `DataFrame` to its `winners` collection:

```
db = get_mongo_database('nobel_prize')

records = df.to_dict('records') 
db[collection].insert(records) 
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO10-1)

Converts the `DataFrame` to a `dict`, using the `records` argument to convert the rows into individual objects.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO10-2)

For PyMongo version 3 and later, use the faster `insert_many` method.

Pandas doesn’t have MongoDB convenience methods comparable to *to_csv* or *read_csv* but it’s easy enough to roll a couple of utility functions to convert from MongoDB to dataframes and back again:

```
def mongo_to_dataframe(db_name, collection, query={},\
                       host='localhost', port=27017,\
                       username=None, password=None,\
                        no_id=True):
    """ create a dataframe from mongodb collection """

    db = get_mongo_database(db_name, host, port, username,\
     password)
    cursor = db[collection].find(query)
    df =  pd.DataFrame(list(cursor))

    if no_id: 
        del df['_id']

    return df

def dataframe_to_mongo(df, db_name, collection,\
                       host='localhost', port=27017,\
                       username=None, password=None):
    """ save a dataframe to mongodb collection """
    db = get_mongo_database(db_name, host, port, username,\
     password)

    records = df.to_dict('records')
    db[collection].insert(records)
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO11-1)

Mongo’s `_id` field will be included in the `DataFrame`. By default, remove the column.

Another way to create `DataFrame`s is to build them from a collection of `Series`. Let’s have a look at that, taking the opportunity to explore `Series` in more detail.

# Series into DataFrames

The key idea with Pandas `Series` is the index. These indices function as labels for the heterogeneous data contained in, say, a row of data. When Pandas operates on more than one data object, these indices are used to align the fields.

`Series` can be created in one of three ways. The first is from a Python list or NumPy array:

```
s = pd.Series([1, 2, 3, 4]) # Series(np.arange(4))
Out:
0    1 # index, value
1    2
2    3
3    4
dtype: int64
```

Note that integer indices are automatically created for our `Series`. If we were adding a row of data to a `DataFrame` (table), we would want to specify the column indices by passing them as a list of integers or labels.

```
s = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])
s
Out:
a    1
b    2
c    3
d    4
dtype: int64
```

Note that the length of the index array should match the length of the data array.

We can specify both data and index using a Python `dict`:

```
s = pd.Series({'a':1, 'b':2, 'c':3})
Out:
a    1
b    2
c    3
dtype: int64
```

If we pass an index array along with the `dict`, Pandas will do the sensible thing, matching the indices to the data array. Any unmatched indices will be set to `NaN` (not a number), and any unmatched data discarded. Note one consequence of having fewer elements than indices is that the series is cast to a `float64` type.

```
s = pd.Series({'a':1, 'b':2}, index=['a', 'b', 'c'])
Out:
a    1.0
b    2.0
c    NaN
dtype: float64

s = pd.Series({'a':1, 'b':2, 'c':3}, index=['a', 'b'])
Out:
a 1
b 2
dtype: int64
```

Finally, we can pass a single, scalar value as data to the `Series`, provided we also specify an index. The scalar value is then applied to all indices.

```
pd.Series(9, {'a', 'b', 'c'})
Out:
a    9
b    9
c    9
dtype: int64
```

`Series` are like NumPy arrays (`ndarray`), which means they can be passed to most NumPy functions:

```
s = pd.Series([1, 2, 3, 4], ['a', 'b', 'c', 'd'])
np.sqrt(s)
Out:
a    1.000000
b    1.414214
c    1.732051
d    2.000000
dtype: float64
```

Slicing operations work as they would with Python lists or `ndarray`s, but note that the index labels are preserved:

```
s[1:3]
Out:
b  2
c  3
dtype: int64
```

And of course, unlike `ndarrays`, multiple datatypes are handled sensibly:

```
pd.Series([1, 2.1, 'foo']) + pd.Series([2, 3, 'bar'])
Out:
0         3 # 1 + 2
1       5.1 # 2.1 + 3
2    foobar # strings correctly concatenated
dtype: object
```

The ability to create and manipulate individual `Series` is particularly important when you are interacting with the NumPy ecosystem, manipulating data from a `DataFrame`, or creating visualizations outside of Pandas’ Matplotlib wrapper.

As `Series` are the building block of `DataFrame`s, it’s easy to join them together to create a `DataFrame`, using Pandas’ `concat` method:

```
names = pd.Series(['Albert Einstein', 'Marie Curie'],\
 name='name') 
categories = pd.Series(['Physics', 'Chemistry'],\
 name='category')

df = pd.concat([names, categories], axis=1) 

df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
```

[![1](assets/1.png)](#ch07.xhtml_co_introduction_to_pandas_CO12-1)

Create our `DataFrame` columns, using the `name` argument, to provide a header label.

[![2](assets/2.png)](#ch07.xhtml_co_introduction_to_pandas_CO12-2)

Concatenate the two `Series` using the `axis` argument of `1` to indicate that the `Series` are columns.

Along with the many ways to create `DataFrame`s from files and databases just discussed, you should now have a solid grounding in getting data into and out of `DataFrame`s.

# Summary

This chapter laid a foundation for the two Pandas-based chapters to come. The core concepts of Pandas—the `DataFrame`, `Index`, and `Series`—were discussed and we saw why Pandas is such a good fit with the type of real-world data that data visualizers deal with, extending the NumPy `ndarray` by allowing the storage of heterogeneous data and adding a powerful indexing system.

With Pandas’ core data structures under our belts, the next few chapters will show you how to use them to clean and process your dataset of Nobel Prize winners, extending your knowledge of the Pandas toolkit and showing you how to go about applying it in a data visualization context.

Now that we know how to get data into and out of a `DataFrame`, it’s time to see what Pandas can do with it. We’ll first see how to give your data a clean bill of health, discovering and fixing anomalies such as duplicate rows, missing fields, and corrupted data.

^([1](#ch07.xhtml_idm45252299822656-marker)) Only if the column name is a string without spaces.

^([2](#ch07.xhtml_idm45252299052128-marker)) If you have problems, you might try a subset of your data [here](http://jsonlint.com) for better feedback.

^([3](#ch07.xhtml_idm45252299019104-marker)) D3 takes a number of other data formats, such as hierarchical (tree type) data or node and link graph formats. [Here’s](https://github.com/d3/d3-hierarchy#hierarchy) an example of a tree hierarchy specified in JSON

^([4](#ch07.xhtml_idm45252298874848-marker)) I recommend using this approach if you want to get a feel for the CSV or JSON parsers. It’s much more convenient than managing local files.

# Chapter 8\. Cleaning Data with Pandas

The previous two chapters introduced Pandas and NumPy, the Numeric Python library it extends. Armed with basic Pandas know-how, we’re ready to start the cleaning stage of our toolchain, aiming to find and eliminate the dirty data in our scraped dataset (see [Chapter 5](#ch05.xhtml_chapter_heavy_scraping)). This chapter will also extend your Pandas knowledge, introducing new methods in a working context.

In [Chapter 7](#ch07.xhtml_chapter_intro_to_pandas), we covered the core components of Pandas: the `DataFrame`, a programmatic spreadsheet capable of dealing with the many different datatypes found in the real world, and its building block, the `Series`, a heterogeneous extension of NumPy’s homogeneous `ndarray`. We also covered how to read from and write to different datastores, including JSON, CSV files, MongoDB, and SQL databases. Now we’ll start to put Pandas through its paces showing how it can be used to clean dirty data. I’ll introduce the key elements of data cleaning using our dirty Nobel Prize dataset as an example.

I’ll take it slowly, introducing key Pandas concepts in a working environment. Let’s first establish why cleaning data is such an important part of a data visualizer’s work.

# Coming Clean About Dirty Data

I think it’s fair to say that most people entering the field of data visualization underestimate, often by a fairly large factor, the amount of time they’re going to spend trying to make their data presentable. The fact is that getting clean datasets that are a pleasure to transform into cool visualizations could well take over half your time. Data in the wild is very rarely pristine, often bearing the sticky paw prints of mistaken manual data entry, missing whole fields due to oversight or parsing errors and/or mixed datetime formats.

For this book, and to pose a properly meaty challenge, our Nobel Prize dataset has been scraped from Wikipedia, a manually edited website with fairly informal guidelines. In this sense, the data is bound to be dirty—humans make mistakes even when the environment is a good deal more forgiving. But even data from the official APIs of—for example, large social media sites—is often flawed, with missing or incomplete fields, scar tissue from countless changes to the data schemas, deliberate misentry, and the like.

So cleaning data is a fundamental part of the job of a data visualizer, stealing time from all the cool stuff you’d rather be doing—which is an excellent reason to get really good at it and free up that drudge time for more meaningful pursuits. And a large part of getting good at cleaning data is choosing the right toolset, which is where Pandas comes in. It’s a great way to slice and dice even fairly large datasets,^([1](#ch08.xhtml_idm45252296845952)) and being comfortable with it could save you a lot of time. That is where this chapter comes in.

To recap, scraping the Nobel data from Wikipedia using Python’s Scrapy library (see [Chapter 5](#ch05.xhtml_chapter_heavy_scraping)) produced an array of JSON objects of the form:

```
{
  "category": "Physics",
  "name": "Albert Einstein",
  "gender": "male",
  "place_of_birth": "Ulm ,  Baden-W\u00fcrttemberg ,
    German Empire",
  "date_of_death": "1955-04-18",
  ...
}
```

The job of this chapter is to turn that array into as clean a data source as possible before we explore it with Pandas in the next chapter.

There are many forms of dirty data, most commonly:

*   Duplicate entries/rows

*   Missing fields

*   Misaligned rows

*   Corrupted fields

*   Mixed datatypes in a column

We’ll now probe our Nobel Prize data for these kinds of anomalies.

First we need to load our JSON data into a `DataFrame`, as shown in the previous chapter (see [“Creating and Saving DataFrames”](#ch07.xhtml_load_save_dataframe)). We can open the JSON data file directly:

```
import pandas as pd

df = pd.read_json(open('data/nobel_winners_full.json'))
```

But, by preference, using our MongoDB database is cleaner and cuts down on the file management. Let’s use the utility function we defined in [“MongoDB”](#ch07.xhtml_mongo_to_dataframe) to load our freshly scraped collection of Nobel Prize winners into a `DataFrame`:

```
df = mongo_to_dataframe('nobel_prize', 'winners') 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO1-1)

Create a `DataFrame` with the entire collection of winners from our `nobel_prize` database.

Now that we’ve got our dirty scraped data into a `DataFrame`, let’s get a broad overview of what we have.

# Inspecting the Data

The Pandas `DataFrame` has a number of methods and properties that give a quick overview of the data contained within. The most general is `info`, which gives a neat summary of the number of data entries by column:

```
df.info()
<class 'pandas.core.frame.DataFrame'>
Int64Index: 1052 entries, 0 to 1051
Data columns (total 12 columns):
born_in           1052 non-null object
category          1052 non-null object
date_of_birth     1044 non-null object
date_of_death     1044 non-null object
gender            1040 non-null object # missing fields
link              1052 non-null object
name              1052 non-null object
country           1052 non-null object
place_of_birth    1044 non-null object
place_of_death    1044 non-null object
text              1052 non-null object
year              1052 non-null int64
dtypes: int64(1), object(11)
memory usage: 106.8 KB
```

You can see that some fields are missing entries. For example, although there are 1,052 rows in our `DataFrame`, there are only 1,040 gender attributes. Note also the handy `memory_usage`—Pandas `DataFrame`s are held in RAM so as datasets increase in size, this number gives a nice indication of how close we are to our machine-specific memory limits.

`DataFrame`’s `describe` method gives a handy statistical summary of relevant columns.

```
df.describe()
Out:
              year
count  1052.000000
mean   1968.729087
std      33.155829
min    1809.000000
25%    1947.000000
50%    1975.000000
75%    1996.000000
max    2014.000000
```

As you can see, by default only numerical columns are described. Already we can see an error in the data, the minimum year being 1809, which is impossible when the first Nobel was awarded in 1901.

`describe` takes an `include` parameter that allows us to specify the column datatypes (`dtype`s) to be assessed. Other than year, the columns in our Nobel Prize dataset are all objects, which are Pandas’ default, catch-all `dtype`, capable of representing any numbers, strings, data times, and more. [Example 8-1](#ch08.xhtml_describe_objects) shows how to get their stats.

##### Example 8-1\. Describing the DataFrame

```
In [140]: df.describe(include=['object']) 
Out[140]:
       born_in  category date_of_birth date_of_death gender  \
count     1052      1052          1044          1044   1040
unique      40         7           853           563      2
top             Physio..    9 May 1947                 male
freq       910       250             4           362    983

                              link             name  \
count                         1052             1052
unique                         893              998
top     http://eg/wiki/...                     Daniel Kahneman
freq                             4                2

          country place_of_birth place_of_death  \
count            1052           1044           1044
unique             59            735            410
top     United States
freq              350             29            409
...
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO2-1)

The `include` argument is a list (or single item) of columnar `dtype`s to summarize.

There’s quite a lot of useful information to be gleaned from the output of [Example 8-1](#ch08.xhtml_describe_objects), such as that there are 59 unique nationalities with the United States, at 350, being the largest group.

One interesting tidbit is that of 1,044 recorded dates of birth, only 853 are unique, which could mean any number of things. Possibly some auspicious days saw the birth of more than one laureate or, wearing our data-cleaning hats, it’s more likely that there are some duplicated winners or that some dates are wrong or have only recorded the year. The duplicated winners hypothesis is confirmed by the observation that of 1,052 name counts, only 998 are unique. Now there have been a few multiple winners but not enough to account for 54 duplicates.

`DataFrame`’s `head` and `tail` methods provide another easy way to get a quick feel for the data. By default, they display the top or bottom five rows, but we can set that number by passing an integer as the first argument. [Example 8-2](#ch08.xhtml_dataframe_head) shows the result of using `head` with our Nobel `DataFrame`.

##### Example 8-2\. Sampling the first five DataFrame rows

```
df.head()
Out:
                  born_in                category   date_of_bi..
0                          Physiology or Medicine  8 October 1..
1  Bosnia and Herzegovina              Literature  9 October 1..
2  Bosnia and Herzegovina               Chemistry   July 23, 1..
3                                           Peace             ..
4                                           Peace    26 July 1..

    date_of_death gender                                      ..
0   24 March 2002   male   http://en.wikipedia.org/wiki/C%C3%A..
1   13 March 1975   male            http://en.wikipedia.org/wi..
2      1998-01-07   male       http://en.wikipedia.org/wiki/Vl..
3             NaN   None  http://en.wikipedia.org/wiki/Institu..
4  6 October 1912   male  http://en.wikipedia.org/wiki/Auguste..

                              name country  \
0                   César Milstein   Argentina
1                     Ivo Andric *               
2                Vladimir Prelog *
3  Institut de Droit International     Belgium
4                Auguste Beernaert     Belgium
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO3-1)

These rows have an entry for the `born_in` field and an asterisk by their name.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO3-2)

The `date_of_death` field has a different time format than the other rows.

The first five winners in [Example 8-2](#ch08.xhtml_dataframe_head) show a couple of useful things. First we see the names in rows 1 and 2 are marked by an asterisk and have an entry in the `born_in` field ![1](assets/1.png). Second, note that row 2 has a different time format for `date_of_death` than the others, and that there are both month-day and day-month time formats in the `date_of_birth` field ![2](assets/2.png). This kind of inconsistency is a perennial problem for human-edited data, particularly dates and times. We’ll see how to fix it with Pandas later.

[Example 8-1](#ch08.xhtml_describe_objects) gives an object count of 1,052 for the `born_in` field, indicating no empty fields, but `head` shows only rows 1 and 2 have content. This suggests that the missing fields are an empty string or space, both of which count as data to Pandas. Let’s change them to a noncounted `NaN`, which will make more sense of the numbers. But first we’re going to need a little primer in Pandas data selection.

# Indices and Pandas Data Selection

Before beginning to clean our data, let’s do a quick recap of basic Pandas data selection, using the Nobel Prize dataset as an example.

Pandas indexes by rows and columns. Usually column indices are specified by the data file, SQL table, and so on, but, as shown in the last chapter, we can set or override these when the `DataFrame` is created by using the `names` argument to pass a list of column names. The columns index is accessible as a `DataFrame` property:

```
# Our Nobel dataset's columns
df.columns
Out: Index([u'born_in', u'category', u'date_of_birth',
...
        u'place_of_death', u'text', u'year'], dtype='object')
```

By default, Pandas specifies a zero-base integer index for the rows, but we can override this by passing a list in the `index` parameter on creation of the `DataFrame` or afterward by setting the `index` property directly. More often we want to use one or more^([2](#ch08.xhtml_idm45252295949008)) of the `DataFrame`’s columns as an index. We can do this using the `set_index` method. If you want to return to the default index, you can use the `reset_index` method, as shown in [Example 8-3](#ch08.xhtml_settingDFindex).

##### Example 8-3\. Setting the DataFrame’s index

```
# set the name field as index
df = df.set_index('name') 
df.head(2)
Out:
                               born_in                category  \
name 
César Milstein                          Physiology or Medicine
Ivo Andric *    Bosnia and Herzegovina              Literature
...

df.reset_index(inplace=True) 

df.head(2)
Out:
             name                 born_in                category  \
0  César Milstein                          Physiology or Medicine  
1    Ivo Andric *  Bosnia and Herzegovina              Literature
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO4-1)

Sets the frame’s index to its name column. Set the result back to `df`.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO4-2)

The rows are now indexed by name.

[![3](assets/3.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO4-3)

Resets the index to its integer. Note that we change it in place this time.

[![4](assets/4.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO4-4)

The index is now by integer position.

###### Note

There are two ways to change a Pandas `DataFrame` or `Series`: by altering the data in place or by assigning a copy. There is no guarantee that in place is faster, plus method-chaining requires that the operation return a changed object. Generally, I use the `df = df.foo(…)` form, but most mutating methods have an `inplace` argument `df.foo(…, inplace=True)`.

Now that we understand the row-columnar indexing system, let’s start selecting slices of the `DataFrame`.

We can select a column of the `DataFrame` by dot notation (where no spaces or special characters are in the name) or square-bracket notation. Let’s take a look at that `born_in` column:

```
bi_col = df.born_in # or bi = df['born_in']
bi_col
Out:
0
1     Bosnia and Herzegovina
2     Bosnia and Herzegovina
3
...
1051
Name: born_in, Length: 1052, dtype: object

type(bi_col)
Out: pandas.core.series.Series
```

Note that the column selection returns a Pandas `Series`, with the `DataFrame` indexing preserved.

`DataFrame`s and `Series` share the same methods for accessing rows/members. `iloc` selects by integer position, `loc` selects by label, and `ix` selects by label with an positional integer fallback. One gotcha with `ix` happens if we use an alternative integer index. In this case, only label-based access is supported and explicit use of `iloc` is needed to specify position.

```
# access the first row
df.iloc[0] # or df.ix[0]
Out:
name                                 César Milstein
born_in
category                             Physiology or Medicine
...

# set the index to 'name' and access by name-label
df.set_index('name', inplace=True)
df.loc['Albert Einstein'] # or df.ix['Albert Einstein']
Out:
                born_in category date_of_birth date_of_death...
Albert Einstein         Physics  1879-03-14    1955-04-18...
...
```

## Selecting Multiple Rows

Standard Python array slicing can be used with a `DataFrame` to select multiple rows:

```
# select the first 10 rows
df[0:10]
Out:
                  born_in                category   date_of_b..
0                          Physiology or Medicine  8 October ..
1  Bosnia and Herzegovina              Literature  9 October ..
...
9                                           Peace      1910-0..
# select the last four rows
df[-4:]
Out:
     born_in                category      date_of_birth date_..
1048                           Peace   November 1, 1878   May..
1049          Physiology or Medicine         1887-04-10    19..
1050                       Chemistry           1906-9-6     1..
1051                           Peace  November 26, 1931      ..
```

The standard way to select multiple rows based on a conditional expression (e.g., is the value of the column `value` greater than `x`) is to create a Boolean mask and use it in a selector. Let’s find all the Nobel Prize winners after the year 2000. First we create a mask by performing a Boolean expression on each of the rows:

```
mask = df.year > 2000 
mask
Out:
0     False
1     False
...
13     True
...
1047     True
1048    False
...
Name: year, Length: 1052, dtype: bool
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO5-1)

`True` for all rows where the `year` field is greater than 2000.

The resulting Boolean mask shares our `DataFrame`’s index and can be used to select all `True` rows:

```
mask = df.year > 2000
winners_since_2000 = df[mask] 
winners_since_2000.count()
Out:
...
year              202 # number of winners since 2000
dtype: int64

winners_since_2000.head()
Out:
...
                                               text  year
13                 François Englert , Physics, 2013  2013
32      Christopher A. Pissarides , Economics, 2010  2010
66                         Kofi Annan , Peace, 2001  2001
87               Riccardo Giacconi *, Physics, 2002  2002
88   Mario Capecchi *, Physiology or Medicine, 2007  2007
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO6-1)

This will return a `DataFrame` containing only those rows where the Boolean `mask` array is `True`.

Boolean masking is a very powerful technique capable of selecting any subset of the data you need. I recommend setting a few targets to practice constructing the right Boolean expressions. Generally, we dispense with the intermediate mask creation:

```
winners_since_2000 = df[df.year > 2000]
```

Now that we can select individual and multiple rows by slicing or using a Boolean mask, in the next sections we’ll see how we can change our `DataFrame`, purging it of dirty data as we go.

# Cleaning the Data

Now that we know how to access our data, let’s see how we can change it for the better, starting with what looks like empty `born_in` fields we saw in [Example 8-2](#ch08.xhtml_dataframe_head). If we look at the count of the `born_in` columns, it doesn’t show any missing rows, which it would were any fields missing or `NaN` (not a number):

```
In [0]: df.born_in.describe()
Out[0]:
count     1052
unique      40
top
freq       910
Name: born_in, dtype: object
```

## Finding Mixed Types

Note that Pandas stores all string-like data using the `dtype` object. A cursory inspection suggests that the column is a mixture of empty and country-name strings. We can quickly check that all the column members are Unicode by mapping the Python [`type`](https://docs.python.org/2/library/functions.xhtml#type) function to all members using the `apply` method and then making a set of the resulting list of column members by type:

```
In [1]: set(df.born_in.apply(type))
Out[1]: {unicode}
```

This shows that all of the `born_in` column members are of type `unicode`. Now let’s replace any empty strings with an empty field.

## Replacing Strings

We want to replace these empty strings with a `NaN`, to prevent them being counted.^([3](#ch08.xhtml_idm45252295090208)) The Pandas `replace` method is tailor-made for this and can be applied to the whole `DataFrame` or individual `Series`:

```
import numpy as np

bi_col.replace('', np.nan, inplace=True)
bi_col
Out:
0                        NaN 
1     Bosnia and Herzegovina
2     Bosnia and Herzegovina
3                        NaN
...

bi_col.count()
Out: 142 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO7-1)

Our empty `''` strings have been replaced with NumPy’s `NaN`.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO7-2)

Unlike the empty strings, the `NaN` fields are discounted.

After replacing the empty strings with `NaN`s, we get a true count of 142 for the `born_in` field.

Let’s replace all empty strings in our `DataFrame` with discounted `NaN`s:

```
df.replace('', np.nan, inplace=True)
```

Pandas allows sophisticated replacement of strings (and other objects) in columns (e.g., allowing you to craft [regex expressions](https://en.wikipedia.org/wiki/Regular_expression), which are applied to whole `Series`, typically `DataFrame` columns). Let’s look at a little example, using the asterisk-marked names in our Nobel Prize `DataFrame`.

[Example 8-2](#ch08.xhtml_dataframe_head) showed that some of our Nobel Prize names are marked with an asterisk, denoting that these winners are recorded by country of birth, not country at the time of winning the prize:

```
df.head()
Out:
...
                              name country  \
0                   César Milstein   Argentina
1                     Ivo Andric *
2                Vladimir Prelog *
3  Institut de Droit International     Belgium
4                Auguste Beernaert     Belgium
```

Let’s set ourselves the task of cleaning up those names by removing the asterisks and stripping any remaining whitespace.

Pandas `Series` have a handy `str` member, which provides a number of useful string methods to be performed on the array. Let’s use it to check how many asterisked names we have:

```
df[df.name.str.contains('\*')]['name'] 
Out:
1              Ivo Andric *
2         Vladimir Prelog *
...
1041       John Warcup Cornforth *
1046      Elizabeth H. Blackburn *
Name: name, Length: 142, dtype: object 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO8-1)

We use `str`’s `contains` method on the `name` column. Note that we have to escape the asterisk (`'\*'`) as this is a regex string. The Boolean mask is then applied to our Nobel Prize `DataFrame` and the resulting names listed.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO8-2)

142 of our 1,052 rows have a name containing `*`.

To clean up the names, let’s replace the asterisks with an empty string and strip any whitespace from the resulting names:

```
df.name = df.name.str.replace('*', '') 
# strip the whitespace from the names
df.name = df.name.str.strip()
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO9-1)

Removes all asterisks in the name fields and return the result to the `DataFrame`.

A quick check shows that the names are now clean:

```
df[df.name.str.contains('\*')]
Out:
Empty DataFrame
```

Pandas `Series` have an impressive number of string-handling functions, enabling you to search and adapt your string columns. You can find a full list of these [in the API docs](http://pandas.pydata.org/pandas-docs/stable/api.xhtml#string-handling).

## Removing Rows

To recap, the 142 winners with `born_in` fields are duplicates, having an entry in the Wikipedia by both the country they were born in and their country when given the prize. Although the former could form the basis of an interesting visualization,^([4](#ch08.xhtml_idm45252294666624)) for our visualization we want each individual prize represented once only and so need to remove these from our `DataFrame`.

We want to create a new `DataFrame` using only those rows with a `NaN` `born_in` field. You might naively assume that a conditional expression comparing the `born_in` field to `NaN` would work here, but by definition^([5](#ch08.xhtml_idm45252294662480)) `NaN` boolean comparisons always return `False`:

```
np.nan == np.nan
Out: False
```

As a result, Pandas provides the dedicated `isnull` method to check for discounted (null) fields:

```
df = df[df.born_in.isnull()] 
df.count()
Out:
born_in             0 # all entries now empty
category          910
...
dtype: int64
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO10-1)

`isnull` produces a Boolean mask with `True` for all rows with an empty `born_in` field.

The `born_in` column is no longer of use, so let’s remove it:^([6](#ch08.xhtml_idm45252294569168))

```
df = df.drop('born_in', axis=1) 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO11-1)

`drop` takes a single label or index (or list of same) as a first argument and an `axis` argument to indicate row (`0` and default) or column (`1`) index.

## Finding Duplicates

Now, a quick Internet search shows that 889 people and organizations have received the Nobel Prize up to 2014\. With 910 remaining rows, we still have a few duplicates or anomalies to account for.

Pandas has a handy `duplicated` method for finding matching rows. This matches by column name or list of column names. Let’s get the list of all duplicates by name:

```
dupes_by_name = df[df.duplicated('name')] 
dupes_by_name.count()
Out:
...
year              46
dtype: int64
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO12-1)

`duplicated` returns a Boolean array with `True` for the first occurrence of any rows with the same `name` field.

Now, a few people have won the Nobel Prize more than once but not 46, which means 40-odd winners are duplicated. Given that the Wikipedia page we scraped listed prize winners by country, the best bet is winners being “claimed” by more than one country.

Let’s look at some of the ways we can find duplicates by name in our Nobel Prize `DataFrame`. Some of these are pretty inefficient, but it’s a nice way to demonstrate a few Pandas functions.

By default, `duplicated` indicates all duplicates after the first occurrence, but it has a `take_last` option to prioritize the last occurrence. By combining these two using a Boolean *or* (|), we can get the full list of duplicates.

```
all_dupes = df[df.duplicated('name')\
               | df.duplicated('name', keep='last')]
all_dupes.count()
Out:
...
year              92
dtype: int64
```

We could also get all the duplicates by testing whether our `DataFrame` rows have a name in the list of duplicate names. Pandas has a handy `isin` method for this.

```
all_dupes = df[df.name.isin(dupes_by_name.name)] 
all_dupes.count()
Out:
...
year              92
dtype: int64
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO13-1)

`dupes_by_name.name` is a column `Series` containing all the duplicated names.

We can also find all duplicates by using Pandas’ powerful `groupby` method, which groups our `DataFrame`’s rows by column or list of columns. It returns a list of key-value pairs with the column value(s) as key and list of rows as values:

```
for name, rows in df.groupby('name'): 
    print('name: %s, number of rows: %d'%(name, len(rows)))

name: A. Michael Spence, number of rows: 1
name: Aage Bohr, number of rows: 1
name: Aaron Ciechanover, number of rows: 1
...
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO14-1)

`groupby` returns an iterator of (group name, group) tuples.

In order to get all duplicate rows, we merely need to check the length of the list of rows returned by key. Anything greater than one has name duplicates. Here we use Pandas’ `concat` method, which takes a list of row lists and creates a `DataFrame` with all the duplicated rows. A Python list constructor is used to filter for groups with more than one row:

```
pd.concat([g for _,g in df.groupby('name')\ 
                     if len(g) > 1])['name']

Out:
121           Aaron Klug
131           Aaron Klug
615      Albert Einstein
844      Albert Einstein
...
489      Yoichiro Nambu
773      Yoichiro Nambu
Name: name, Length: 92, dtype: object
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO15-1)

Create a Python list by filtering the `name` row groups for those with more than one row (i.e., duplicated names).

# Different paths to the same goal

With a large library like Pandas, there are usually a number of ways to achieve the same thing. With small datasets like our Nobel Prize winners, any one will do, but for large datasets there could be significant performance implications. Just because Pandas will do what you ask doesn’t mean it’s necessarily efficient. With a lot of complex data manipulation going on behind the scenes, it’s a good idea to be prepared to be flexible and alert to inefficient approaches.

## Sorting Data

Now that we have our `all_dupes` `DataFrame`, with all duplicated rows by name, let’s use it to demonstrate Pandas’ `sort` method.

Pandas provides a sophisticated `sort` method for the `DataFrame` and `Series` classes, capable of sorting on multiple column names.

```
df2 = pd.DataFrame(\
     {'name':['zak', 'alice', 'bob', 'mike', 'bob', 'bob'],\
      'score':[4, 3, 5, 2, 3, 7]})
df2.sort_values(['name', 'score'],\ 
        ascending=[1,0]) 

Out:
    name  score
1  alice      3
5    bob      7
2    bob      5
4    bob      3
3   mike      2
0    zak      4
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO16-1)

Sorts the `DataFrame` first by name, then by score within those subgroups. Older Pandas versions use `sort`, now deprecated.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO16-2)

Sorts the names in alphabetical ascending order; sorts scores from high to low.

Let’s sort the `DataFrame` of `all_dupes` by name and then look at the name, country, and year columns:

```
In [306]: all_dupes.sort_values('name')\
  [['name', 'country', 'year']]
Out[306]:
                          name         country  year
121                 Aaron Klug    South Africa  1982
131                 Aaron Klug  United Kingdom  1982
615            Albert Einstein     Switzerland  1921
844            Albert Einstein         Germany  1921
...
910                Marie Curie          France  1903
919                Marie Curie          France  1911
706     Marie Skłodowska-Curie          Poland  1903
709     Marie Skłodowska-Curie          Poland  1911
...
650              Ragnar Granit          Sweden  1967
960              Ragnar Granit         Finland  1809
...
396              Sidney Altman   United States  1990
995              Sidney Altman          Canada  1989
...
[92 rows x 3 columns]
```

This output shows that, as expected, some winners have been attributed twice for the same year with different countries. It also reveals a few other anomalies. Although Marie Curie did win a Nobel Prize twice, she’s included here with both French and Polish nationalities.^([7](#ch08.xhtml_idm45252293818384)) The fairest thing here is to split the spoils between Poland and France while settling on the single compound surname. We have also found our anomalous year of 1809 at row 960\. Sidney Altman is both duplicated and given the wrong year of 1990.

## Removing Duplicates

Let’s go about removing the duplicates we just identified and start compiling a little cleaning function.

###### Tip

Changing rows by numeric index is fine if you know your dataset is stable and don’t anticipate running any of your cleaning scripts again. But if, as in the case of our scraped Nobel Prize data, you may want to run the same cleaning script on an updated dataset, it’s much better to use stable indicators (i.e., grab the row with name Marie Curie and year 1911, not index 919).

A more robust way of changing the country of a specific row is to use stable column values to select the row rather than its index. So to change Marie Curie’s 1911 prize country to France, we can use a Boolean mask with the `loc` method to select a row and then set its country column to France. Note that we need to specify the Unicode to include the Polish ł.

```
df.loc[(df.name == u'Marie Sk\u0142odowska-Curie') &\
      (df.year == 1911), 'country'] = 'France'
```

As well as changing Marie Curie’s country, we want to remove or drop some rows from our `DataFrame`, based on column values. There are two ways we can do this, firstly by using the `DataFrame`’s `drop` method, which takes a list of index labels, or by creating a new `DataFrame` with a Boolean mask that filters the rows we want to drop. If we use `drop`, we can use the `inplace` argument to change the existing `DataFrame`.

In the following code, we drop our duplicate Sidney Altman row by creating a `DataFrame` with the single row we want (remember, index labels are preserved) and passing that index to the `drop` method and changing the `DataFrame` in place:

```
df.drop(df[(df.name == 'Sidney Altman') &\
 (df.year == 1990)].index,
    inplace=True)
```

Another way to remove the row is to use the same Boolean mask with a logical not (~) to create a new `DataFrame` with all rows except the one(s) we’re selecting:

```
df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
```

Let’s add this change and all current modifications to a `clean_data` method:

```
def clean_data(df):
    df = df.replace('', np.nan)
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == u'Marie Sk\u0142odowska-Curie') &\
           (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') &\
     (df.year == 1990))]
    return df
```

We now have a mix of valid duplicates (those few multiple Nobel Prize winners) and those with dual country. For the purposes of our visualization, we want each prize to count only once so have to discard half the dual-country prizes. The easiest way is to use the `duplicated` method, but because we collected the winners alphabetically by country, this would favor those nationalities with first letters earlier in the alphabet. Short of a fair amount of research and debate, the fairest way seems to pick one out at random and discard it. There are various ways to do this, but the simplest is to randomize the order of the rows before using `drop_duplicates`, a Pandas method that drops all duplicated rows after the first encountered or, with the `take_last` argument set to `True`, all before the last.

NumPy has a number of very useful methods in its `random` module, of which `permutation` is perfect for randomizing the row index. This method takes an array (or Pandas index) of values and shuffles them. We can then use the `DataFrame` `reindex` method to apply the shuffled result. Note that we drop those rows sharing both name and year, which will preserve the legitimate double winners with different years for their prizes.

```
df = df.reindex(np.random.permutation(df.index)) 
df = df.drop_duplicates(['name', 'year'])        
df = df.sort_index()                             
df.count()
Out:
...
year              865
dtype: int64
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO18-1)

Create a shuffled version of `df`’s index and reindex `df` with it.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO18-2)

Drop all duplicates sharing name and year.

[![3](assets/3.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO18-3)

Return the index to sorted-by-integer position.

If our data wrangling has been successful, we should have only valid duplicates left, those vaunted double-prize winners. Let’s list the remaining duplicates to check:

```
In : df[df.duplicated('name') |
             df.duplicated('name', keep='last')]\ 
             .sort_values(by='name')\
             [['name', 'country', 'year', 'category']]
Out:
                       name     country  year   category
548        Frederick Sanger  United Kingdom  1958  Chemistry
580        Frederick Sanger  United Kingdom  1980  Chemistry
292            John Bardeen   United States  1956    Physics
326            John Bardeen   United States  1972    Physics
285        Linus C. Pauling   United States  1954  Chemistry
309        Linus C. Pauling   United States  1962      Peace
706  Marie Skłodowska-Curie          Poland  1903    Physics
709  Marie Skłodowska-Curie          France  1911  Chemistry
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO19-1)

We combine duplicates from the first with the last to get them all. If using an older version of Pandas, you may need to use the argument `take_last=True`.

A quick Internet check shows that we have the correct four double-prize winners.

Assuming we’ve caught the unwanted duplicates,^([10](#ch08.xhtml_idm45252293033904)) let’s move on to other “dirty” aspects of the data.

## Dealing with Missing Fields

Let’s see where we stand as far as *null* fields are concerned by counting our `DataFrame`:

```
df.count()
Out:
category          864 # missing field
date_of_birth     857
date_of_death     566
gender            858 # seven missing genders
link              865
name              865
country           865
place_of_birth    831
place_of_death    524
text              865
year              865
dtype: int64
```

We appear to be missing a `category` field, which suggests a data entry mistake. If you remember, while scraping our Nobel Prize data we checked the category against a valid list (see [Example 5-3](#ch05.xhtml_scrapy_process_li)). One of them appears to have failed this check. Let’s find out which one it is by grabbing the row where the category field is null and showing its name and text columns:

```
df[df.category.isnull()][['name', 'text']]
Out:
              name                            text
922  Alexis Carrel  Alexis Carrel , Medicine, 1912
```

We saved the original link text for our winners and, as you can see, Alexis Carrel was listed as winning the Nobel prize for `Medicine`, when it should have been `Physiology or Medicine`. Let’s correct that now:

```
...
df.ix[df.name == 'Alexis Carrel', 'category'] =\
 'Physiology or Medicine'
```

We are also missing `gender` for seven winners. Let’s list them:

```
df[df.gender.isnull()]['name']
Out:
3                        Institut de Droit International
156                              Friends Service Council
574                                Amnesty International
650                                        Ragnar Granit
947                             Médecins Sans Frontières
1000    Pugwash Conferences on Science and World Affairs
1033                  International Atomic Energy Agency
Name: name, dtype: object
```

With the exception of Ragnar Granit, all these are genderless (missing person data) institutions. The focus of our visualization is on individual winners, so we’ll remove these while establishing Ragnar Granit’s gender:

```
...
def clean_data(df):
...
    df.ix[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # remove genderless entries
```

Let’s see where those changes leave us by performing another count on our `DataFrame`:

```
df.count()
Out:
category          858
date_of_birth     857 # missing field
...
year              858
dtype: int64
```

Having removed all the institutions, all entries should have at least a date of birth. Let’s find the missing entry and fix it:

```
df[df.date_of_birth.isnull()]['name']
Out:
782    Hiroshi Amano
Name: name, dtype: object
```

Probably because Hiroshi Amano is a very recent (2014) winner, his date of birth was not available to be scraped. A quick web search establishes Amano’s date of birth, which we add to the `DataFrame` by hand:

```
...
    df.ix[df.name == 'Hiroshi Amano', 'date_of_birth'] =\
    '11 September 1960'
```

We now have 858 individual winners. Let’s do a final count to see where we stand:

```
df.count()
Out:
category          858
date_of_birth     858
date_of_death     566
gender            858
link              858
name              858
country           858
place_of_birth    831
place_of_death    524
text              858
year              858
dtype: int64
```

The key fields of `category`, `date_of_birth`, `gender`, `country`, and `year` are all filled and there’s a healthy amount of data in the remaining stats. All in all, there’s enough clean data to form the basis for a rich visualization.

Now let’s put on the finishing touches by making our temporal fields more usable.

## Dealing with Times and Dates

Currently the `date_of_birth` and `date_of_death` fields are represented by strings. As we’ve seen, Wikipedia’s informal editing guidelines have led to a number of different time formats. Our original `DataFrame` shows an impressive variety of formats in the first 10 entries:

```
df[['name', 'date_of_birth']]
Out[14]:
                             name      date_of_birth
0                  César Milstein     8 October 1927
...
2               Vladimir Prelog *      July 23, 1906
...
9                    Georges Pire         1910-02-10
...
```

In order to compare the date fields (for example, subtracting the prize *year* from *date of birth* to give the winners’ ages), we need to get them into a format that allows such operations. Unsurprisingly, Pandas is good with parsing messy dates and times, converting them by default into the NumPy `datetime64` object, which has a slew of useful methods and operators.

Converting a time column to `datetime64`, we use Pandas’ `to_datetime` method:

```
pd.to_datetime(df.date_of_birth, errors='raise') 
Out:
0    1927-10-08
4    1829-07-26
...
1050   1906-09-06
1051   1931-11-26
Name: date_of_birth, Length: 858, dtype: datetime64[ns]
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO20-1)

`errors`' default is `ignore`, but we want them flagged.

By default `to_datetime` ignores errors, but here we want to know if Pandas has been unable to parse a `date_of_birth`, giving us the opportunity to fix it manually. Thankfully, the conversion passes without error.

Running `to_datetime` on the `date_of_birth` field raises a `ValueError` and an unhelpful one at that, giving no indication of the entry that triggered it.

```
In [143]: pd.to_datetime(df.date_of_death, errors='raise')
--------------------------------------------------------------
ValueError                   Traceback (most recent call last)
...
    301     if arg is None:

ValueError: month must be in 1..12
```

One naive way to find the bad dates would be to iterate through our rows of data, and catch and display any errors. Pandas has a handy `iterrows` method that provides a row iterator. Combined with a Python `try-except` block, this successfully finds our problem date fields.

```
for i,row in df.iterrows():
    try:
        pd.to_datetime(row.date_of_death, errors='raise') 
    except:
        print '%s(%s, %d)'%(row.date_of_death.ljust(30),\ 
                            row['name'], i) 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO21-1)

Run `to_datetime` on the individual row and catch any errors.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO21-2)

We left-justify the date of death in a text column of width 30.

[![3](assets/3.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO21-3)

Pandas rows have a masking `Name` property, so we use string-key access with `[`*`name`*`]`.

This lists the offending rows:

```
1968-23-07              (Henry Hallett Dale, 150)
May 30, 2011 (aged 89)  (Rosalyn Yalow, 349)
living                  (David Trimble, 581)
Diederik Korteweg       (Johannes Diderik van der Waals, 746)
living                  (Shirin Ebadi, 809)
living                  (Rigoberta Menchú, 833)
1 February 1976, age 74 (Werner Karl Heisenberg, 858)
```

which is a good demonstration of the kind of data errors you get with collaborative editing.

Although the last method works, whenever you find yourself iterating through rows of a Pandas `DataFrame`, you should pause for a second and try to find a better way, one that exploits the multirow array handling that is a fundamental aspect of Pandas’ efficiency.

A better way to find the bad dates exploits the fact that Pandas’ `to_datetime` method has a `coerce` argument, which, if `True`, converts any date exceptions to `NaT` (not a time), the temporal equivalent of `NaN`. We can then create a Boolean mask out of the resulting `DataFrame` based on the `NaT` date rows, producing [Figure 8-1](#ch08.xhtml_clean_dodgy_dates).

```
with_death_dates = df[df.date_of_death.notnull()] 
bad_dates = pd.isnull(pd.to_datetime(\
            with_death_dates.date_of_death, errors='coerce')) 
with_death_dates[bad_dates][['category', 'date_of_death',\
'name']]
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO22-1)

Gets all rows with non-null date fields.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO22-2)

Creates a Boolean mask for all bad dates in `with_death_dates` by checking against null (`NaT`) after coercing failed conversions to `NaT`. For older Pandas versions, you may need to use `coerce=True`.

![dvpj 0901](assets/dvpj_0901.png)

###### Figure 8-1\. The unparseable date fields

Depending on how fastidious you want to be, these can be corrected by hand or coerced to NumPy’s time equivalent of `NaN`, `NaT`. We’ve got more than 500 valid dates of death, which is enough to get some interesting time stats, so we’ll run `to_datetime` again and force errors to null:

```
df.date_of_death = pd.to_datetime(df.date_of_death,\
errors='coerce')
```

Now that we have our time fields in a usable format, let’s add a field for the age of the winner on receiving his/her Nobel Prize. In order to get the year value of our new dates, we need to tell Pandas that it’s dealing with a date column, using the `DatetimeIndex` method.

```
df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
.year 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO23-1)

Convert the column to a `DatetimeIndex`, an `ndarray` of `datetime64` data, and use the `year` property.

Let’s use our new `award_age` field to see the youngest recipients of the Nobel Prize:

```
# use +sort+ for older Pandas
df.sort_values('award_age').iloc[:10]\
        [['name', 'award_age', 'category', 'year']]
Out:
                       name  award_age      category  year
725        Malala Yousafzai         17         Peace  2014 
525  William Lawrence Bragg         25       Physics  1915
626    Georges J. F. Köhler         30  P...Medicine  1976
247           Carl Anderson         31       Physics  1936
858  Werner Karl Heisenberg         31       Physics  1932
294           Tsung-Dao Lee         31       Physics  1957
146              Paul Dirac         31       Physics  1933
226         Tawakkol Karman         32         Peace  2011
986    Frederick G. Banting         32  P...Medicine  1923
877        Rudolf Mössbauer         32       Physics  1961
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO24-1)

For activism for female education, I’d recommend reading more about [Malala’s inspirational story](http://en.wikipedia.org/wiki/Malala_Yousafzai).

Now we have our date fields in a manipulable form, let’s have a look at the full `clean_data` function, which summarizes this chapter’s cleaning efforts.

# The Full clean_data Function

For manually edited data like scraped Wikipedia datasets, it’s unlikely that you’ll catch all the errors on a first pass. So expect to pick up a few during the data exploration phase. Nevertheless, our Nobel Prize dataset is looking very usable. We’ll declare it clean enough and the job of this chapter done. [Example 8-4](#ch08.xhtml_clean_data) shows the steps we used to achieve this cleaning feat.

##### Example 8-4\. The full Nobel Prize dataset cleaning function

```
def clean_data(df):
    df = df.replace('', np.nan)
    df_born_in = df[df.born_in.notnull()] 
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == u'Marie Sk\u0142odowska-Curie') &\
           (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
    df = df.reindex(np.random.permutation(df.index)) 
    df = df.drop_duplicates(['name', 'year'])
    df = df.sort_index()
    df.ix[df.name == 'Alexis Carrel', 'category'] =\
        'Physiology or Medicine'
    df.ix[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # remove institutional prizes
    df.ix[df.name == 'Hiroshi Amano', 'date_of_birth'] =\
    '11 September 1960'
    df.date_of_birth = pd.to_datetime(df.date_of_birth) 
    df.date_of_death = pd.to_datetime(df.date_of_death,\
    errors='coerce')
    df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
    .year
    return df, df_born_in
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO25-1)

Makes a `DataFrame` containing the rows with `born_in` fields.

[![2](assets/2.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO25-2)

Removes duplicates from the `DataFrame` after randomizing the row order.

[![3](assets/3.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO25-3)

Converts the date columns to the practical `datetime64` datatype.

# Saving the Cleaned Dataset

Now let’s save the results of our cleaning function to our Mongo database using the utility method we wrote in the last chapter (see [“MongoDB”](#ch07.xhtml_mongo_to_dataframe)).

```
df_clean, df_born_in = clean_data()

dataframe_to_mongo(df_clean, 'nobel_prize', 'winners') 
dataframe_to_mongo(df_born_in, 'nobel_prize', 'winners_born_in')
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO26-1)

Save the cleaned `DataFrame` to the `nobel_prize` database, collection name `winners_cleaned`.

Let’s also save a copy of our `df_clean` `DataFrame` to an SQLite `nobel_prize` database in a local *data* directory. We’ll use this to demonstrate the Flask-Restless SQL web API in [Link to Come]. Three lines of Python and the data frame’s `to_sql` method do the job succinctly (see [“SQL”](#ch07.xhtml_sect_pandas_sql) for more details):

```
import sqlalchemy

engine = sqlalchemy.create_engine(\
'sqlite:///data/nobel_prize.db')
df_clean.to_sql('winners', engine)
```

## Merging DataFrames

At this point, we can also create a merged database of our clean `winners` data and the image and biography dataset we scraped in [“Scraping Text and Images with a Pipeline”](#ch05.xhtml_scraping_bio). This will provide a good opportunity to demonstrate Pandas’ ability to merge `DataFrame`s. The following code shows how to merge `df_clean` and the bio dataset:

```
# Read the Scrapy bio-data into a DataFrame
df_winners_bios = pd.read_json(\
open('data/scrapy_nwinners_minibio.json'))

df_winners_all = pd.merge(df_clean, df_winners_bios,\
how='outer', on='link') 
```

[![1](assets/1.png)](#ch08.xhtml_co_cleaning_data_with_pandas_CO27-1)

[Panda’s `merge`](http://bit.ly/1UT8fd7) takes two `DataFrame`s and merges them based on shared column name(s) (`link`, in this case). The [`how`](http://bit.ly/1UdUSC2) argument specifies how to determine which keys are to be included in the resulting table and works in the same way as SQL joins. In this case, `outer` specifies a `FULL_OUTER_JOIN`.

Merging the two `DataFrame`s results in redundancies in our merged dataset, with more than the 858 winning rows:

```
df_winners_all.count()
Out:
award_age         1023
category          1023
...
bio_image          978
mini_bio          1086
```

We can easily remove these by using `drop_duplicates` to remove any rows that share a `link` and `year` field after removing any rows without a `name` field:

```
df_winners_all = df_winners_all[~df_winners_all.name.isnull()]\
.drop_duplicates(subset=['link', 'year'])
```

A quick count shows that we now have the right number of winners with images for 770 and a `mini_bio` for all but one:

```
df_winners_all.count()
award_age         858
category          858
...
bio_image         770
mini_bio          857
dtype: int64
```

While we’re cleaning our dataset, let’s see which winner is missing a `mini_bio` field:

```
df_winners_all[df_winners_all.mini_bio.isnull()]
Out:
...
                                            link        name  \
229  http://en.wikipedia.org/wiki/L%C3%AA_%C3...  Lê Ðức Thọ
...
```

It turns out to be a Unicode error in creating the Wikipedia link for Lê Ðức Thọ, the Vietnamese Peace Prize winner. This can be corrected by hand.

It only remains to save our merged dataset to MongoDB:

```
dataframe_to_mongo(df_winners_all, 'nobel_prize', 'winners_all')
```

With our cleaned data in the database, we’re ready to start exploring it in the next chapter.

# Summary

In this chapter, you learned how to clean a fairly messy dataset, producing data that will be much nicer to explore and generally work with. Along the way, a number of new Pandas methods and techniques were introduced to extend the last chapter’s introduction to basic Pandas.

In the next chapter, we will use our newly minted dataset to start getting a feel for the Nobel Prize recipients, their country, gender, age, and any interesting correlations (or lack thereof) we can find.

^([1](#ch08.xhtml_idm45252296845952-marker)) *Large* is a very relative term, but Pandas will take pretty much whatever will fit in your computer’s RAM memory, which is where `DataFrame`s live.

^([2](#ch08.xhtml_idm45252295949008-marker)) Pandas supports multiple indices using the `MultiIndex` object. This provides a very powerful way of refining higher-dimensional data. Check out the details [in the Pandas documentation](http://pandas.pydata.org/pandas-docs/stable/advanced.xhtml#advanced).

^([3](#ch08.xhtml_idm45252295090208-marker)) By default, Pandas uses NumPy’s `NaN` (not a number) float to designate missing values.

^([4](#ch08.xhtml_idm45252294666624-marker)) One interesting visualization might be charting the migration of Nobel Prize winners from their homeland.

^([5](#ch08.xhtml_idm45252294662480-marker)) See IEEE 754 and [*http://en.wikipedia.org/wiki/NaN*](http://en.wikipedia.org/wiki/NaN).

^([6](#ch08.xhtml_idm45252294569168-marker)) As you’ll see in the next chapter, the `born_in` fields contain some interesting information about the movements of Nobel Prize winners. We’ll keep a copy of them for that purpose.

^([7](#ch08.xhtml_idm45252293818384-marker)) While France was Curie’s adopted country, she retained Polish citizenship and named her first discovered radioactive isotope *polonium* after her home country.

^([8](#ch08.xhtml_idm45252293642192-marker)) Some users dismiss such warnings as nannying paranoia. See the discussion [on Stack Overflow](http://stackoverflow.com/questions/20625582/how-to-deal-with-this-pandas-warning).

^([9](#ch08.xhtml_idm45252293602000-marker)) They can be turned off with `pd.options.mode.chained_assignment = None # default=`*`warn`*.

^([10](#ch08.xhtml_idm45252293033904-marker)) Depending on the dataset, the cleaning phase is unlikely to catch all transgressors.

# Chapter 9\. Visualizing Data with Matplotlib

As a data visualizer, one of the best ways to come to grips with your data is to visualize it interactively, using the full range of charts and plots that have evolved to summarize and refine datasets. Conventionally, the fruits of this exploratory phase are then presented as static figures, but increasingly they are used to construct more engaging interactive web-based charts, such as the cool D3 visualizations you have probably seen (one of which we’ll be building in [Link to Come]).

Python’s Matplotlib and its family of extensions (such as the statistically focused Seaborn) form a mature and very customizable plotting ecosystem. Matplotlib plots can be used interactively by IPython (the Qt and Notebook versions), providing a very powerful and intuitive way of finding interesting nuggets in your data. In this chapter we’ll introduce Matplotlib and one of its great extensions, Seaborn.

# Pyplot and Object-Oriented Matplotlib

Matplotlib can be more than a little confusing, especially if you start randomly sampling examples online. The main complicating factor is that there are two main ways to create plots, which are similar enough to be confused but different enough to lead to a lot of frustrating errors. The first way uses a global state machine to interact directly with Matplotlib’s `pyplot` module. The second, object-oriented approach uses the more familiar notion of figure and axes classes to provide a programmatic alternative. I’ll clarify their differences in the sections ahead, but as a rough rule of thumb, if you’re working interactively with single plots, `pyplot`’s global state is a convenient shortcut. For all other occasions, it makes sense to explicitly declare your figures and axes using the object-oriented approach.

# Starting an Interactive Session

We will be using a [Jupyter notebook](http://jupyter.org) for our interactive visualization. Use the following command to start a session:

```
$ jupyter notebook
```

You can then use one of the [Matplotlib magic commands](http://bit.ly/1UAH8on) within the IPython session to enable interactive Matplotlib. On its own, `%matplotlib` will use the default GUI backend to create a plotting window, but you can specify the backend directly. The following should work on standard and Qt console IPython:^([1](#ch09.xhtml_idm45252290762816))

```
%matplotlib [qt | osx | wx ...]
```

To get inline graphics in the Notebook or Qt console, you can use the `inline` directive. Note that with inline plots, you can’t amend them after creation, unlike the standalone Matplotlib window:

```
%matplotlib inline
```

Whether you are using Matplotlib interactively or in Python programs, you’ll use similar imports:

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

###### Note

You will find many examples of Matplotlib using `pylab`. Pylab is a convenience module that bulk-imports `matplotlib.pyplot` (for plotting) and NumPy in a single namespace. Pylab is pretty much deprecated now, but even were it not, I’d still recommend avoiding this namespace and merging and importing `pyplot` and `numpy` explicitly.

While NumPy and Pandas are not mandatory, Matplotlib is designed to play well with them, handling NumPy `array`s and, by association, Pandas `Series`.

The ability to create inline plots is key to enjoyable interaction with Matplotlib, and we achieve this in IPython with the following “magic”^([2](#ch09.xhtml_idm45252290742576)) injunction:

```
In [0]: %matplotlib inline
```

Your Matplotlib plots will now be inserted into your IPython workflow. This works with Qt and Notebook versions. In the Notebooks, the plots are incorporated into the active cell.

# Amending Plots

In inline mode, after an IPython cell or (multi-line) input has been run, the drawing context is flushed. This means you cannot change the plot from a previous cell or input using the `gcf` (get current figure) method but have to repeat all the plot commands with any additions or amendments in a new input/cell.

# Interactive Plotting with Pyplot’s Global State

The `pyplot` module provides a global state that you can manipulate interactively.^([3](#ch09.xhtml_idm45252290710160)) This is intended for use in interactive data exploration and is best when you are creating simple plots, usually containing single figures. `pyplot` is convenient and many of the examples you’ll see use it, but for more complex plotting Matplotlib’s object-oriented API (which we’ll see shortly) comes into its own. Before demoing use of the global plot, let’s create some random data to display, courtesy of Panda’s useful `period_range` method:

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d') 
x = x.to_timestamp().to_pydatetime() 
y = np.random.randn(200, 3).cumsum(0) 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO1-1)

Creates a Pandas `datetime` index with 200 day (`d`) elements, starting from the current time (`datetime.now()`).

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO1-2)

Converts `datetime` index to Python `datetimes`.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO1-3)

Creates three 200-element random arrays summed along the 0 axis.

We now have a y-axis with 200 time slots and three random arrays for the complementary x values. These are provided as separate arguments to the `(line)plot` method:

```
plt.plot(x, y)
```

This gives us the not particularly inspiring chart shown in [Figure 9-1](#ch09.xhtml_mpl_3lines_default). Note how Matplotlib deals naturally with a multidimensional NumPy line array.

![dvpj 1001](assets/dvpj_1001.png)

###### Figure 9-1\. Default line plot

Although Matplotlib’s defaults are, by general consensus, less than ideal, one of its strengths is the sheer amount of customization you can perform. This is why there is a rich ecosystem of chart libraries that wrap Matplotlib with better defaults, more attractive color schemes, and more. Let’s see some of this customization in action by using vanilla Matplotlib to tailor our default plot.

## Configuring Matplotlib

Matplotlib provides a wide range of [configurations](http://bit.ly/1ZWSMKA), which can be specified in a [`matplotlibrc` file](http://bit.ly/1UTaxJ1) or dynamically, through the dictionary-like `rcParams` variable. Here we change the width and default color of our plot lines:

```
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # red
```

You can find a sample `matplotlibrc` file at the [main site](http://bit.ly/21r1YHF).

As well as using the `rcParams` variable, you can use the `gcf` (get current figure) method to grab the currently active figure and manipulate it directly.

Let’s see a little example of configuration, setting the current figure’s size.

## Setting the Figure’s Size

If your plot’s default readability is poor or the width-to-height ratio suboptimal, you will want to change its size. By default, Matplotlib uses inches for its plotting size. This makes sense when you consider the many backends (often vector-graphic-based) that Matplotlib can save to. Here we use `pyplot` to set the figure size to eight by four inches, using `rcParams` and `gcf`:

```
# set figure size to 8 by 4 inches
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

## Points, Not Pixels

Matplotlib uses points, not pixels, to measure the size of its figures. This is the accepted measure for print-quality publications, and Matplotlib is used to deliver publication-quality images.

By default a point is approximately 1/72 of an inch wide, but Matplotlib allows you to adjust this by changing the dots-per-inch (dpi) for any figures generated. The higher this number, the better the quality of the image. For the purpose of the inline figures shown interactively during IPython sessions, the resolution is usually a product of the backend engine being used to generate the plots (e.g., Qt, WXAgg, tkinter). See [here](https://matplotlib.org/stable/tutorials/introductory/usage.xhtml#backend) for an explanation of backends.

## Labels and Legends

[Figure 9-1](#ch09.xhtml_mpl_3lines_default) needs, among other things, to tell us what the lines mean. Matplotlib has a handy legend box for line labeling, which, like most things Matplotlib, is heavily configurable. Labeling our three lines involves a little indirection as the `plot` method only takes one label, which it applies to all lines generated. Usefully, the plot command returns all `Line2D` objects created. These can be used by the `legend` method to set individual labels.

```
plots = plt.plot(x,y)
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

The [`legend`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.legend.xhtml) method can set labels, suggest a location for the legend box, and configure a number of other things:

```
plt.legend(plots, ('foo', 'bar', 'baz'), 
           loc='best', 
           framealpha=0.5, 
           prop={'size':'small', 'family':'monospace'}) 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO2-1)

Sets the labels for our three plots.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO2-2)

Using the `best` location should avoid obscuring lines.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO2-3)

Sets the legend’s transparency.

[![4](assets/4.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO2-4)

Here we adjust the font properties of the legend.^([4](#ch09.xhtml_idm45252290272080))

## Titles and Axes Labels

Adding a title and label for your axes is as easy as can be:

```
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

You can add some text with the `figtext` method:^([5](#ch09.xhtml_idm45252290250080))

```
plt.figtext(0.995, 0.01, 
            u'© Acme designs 2021',
            ha='right', va='bottom') 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO3-1)

The location of the text proportionate to figure size.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO3-2)

Horizontal (`ha`) and vertical (`va`) alignment.

The complete code is shown in [Example 9-1](#ch09.xhtml_mpl_3lines_custom_code) and the resulting chart in [Figure 9-2](#ch09.xhtml_mpl_3lines_custom).

##### Example 9-1\. Customized line chart

```
plots = plt.plot(x, y)
plt.legend(plots, ('foo', 'bar', 'baz'), loc='best,
                    framealpha=0.25,
                    prop={'size':'small', 'family':'monospace'})
plt.gcf().set_size_inches(8, 4)
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
plt.grid(True) 
plt.figtext(0.995, 0.01, u'\u00a9 Acme Designs 2021',
ha='right', va='bottom')
plt.tight_layout() 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO4-1)

This will add a dotted grid to the figure, marking the axis ticks.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO4-2)

The [`tight_layout` method](http://bit.ly/1Qc75KX) should guarantee that all your plot elements are within the figure box. Otherwise, you might find tick-labels or legends truncated.

![dvpj 1002](assets/dvpj_1002.png)

###### Figure 9-2\. Customized line chart

We used the `tight_layout` method in [Example 9-1](#ch09.xhtml_mpl_3lines_custom_code) to prevent plot elements from being obscured or truncated. `tight_layout` has been known to cause problems with some systems, particularly OS X. If you have any problems, this [issue thread](https://github.com/matplotlib/matplotlib/issues/1852) may help. As of now, the best advice is to use the `set_tight_layout` method on the current figure:

```
plt.gcf().set_tight_layout(True)
```

## Saving Your Charts

One area where Matplotlib shines is in saving your plots, providing many output formats.^([6](#ch09.xhtml_idm45252289959696)) The available formats depend on the backends available, but generally PNG, PDF, PS, EPS, and SVG are supported.

Saving is as simple as this:

```
plt.tight_layout() # force plot into figure dimensions
plt.savefig('mpl_3lines_custom.svg')
```

You can set the format explicitly using `format="svg"`, but Matplotlib understands the *.svg* suffix. To avoid truncated labels, use the `tight_layout` method.^([7](#ch09.xhtml_idm45252289924640))

# Figures and Object-Oriented Matplotlib

As just shown, interactively manipulating Pyplot’s global state works fine for quick data sketching and single-plot work. However, if you want to have more control over your charts, Matplotlib’s `figure` and `axes` OOP approach is the way to go. Most of the more advanced plotting demos you see will be done this way.

In essence, with OOP Matplotlib we are dealing with a `figure`, which you can think of as a drawing area with one or more axes (or plots) embedded in it. Both `figure`s and `axes` have properties that can be independently specified. In this sense, the interactive `pyplot` route discussed earlier was plotting to a single axis of a global figure.

We can create a figure by using Pyplot’s `figure` method:

```
fig = plt.figure(
          figsize=(8, 4), # figure size in inches
          dpi=200, # dots per inch
          tight_layout=True, # fit axes, labels, etc. to canvas
          linewidth=1, edgecolor='r' # 1 pixel wide, red border
          )
```

As you can see, figures share a subset of properties with the global `pyplot` module. These can be set on creation of the figure or through similar methods (i.e., `fig.text()` as opposed to `plt.fig_text()`). Each `figure` can have multiple axes, each of which is analogous to the single, global plot state but with the considerable advantage that multiple axes can exist on one figure, each with independent properties.

## Axes and Subplots

The `figure.add_axes` method allows precise control over the position of axes within a figure (e.g., enabling you to embed a smaller plot within the main). Positioning of plot elements uses a 0 → 1 coordinate system, where 1 is the width or height of the figure. You can specify the position using a four-element list or tuple to set bottom-left and top-right bounds [bottom(h*0.2), left(w*0.2), top(h*0.8), right(w*0.8)]:

```
fig.add_axes([0.2, 0.2, 0.8, 0.8])
```

[Example 9-2](#ch09.xhtml_mpl_add_axes_code) shows the code needed to insert smaller axes into larger ones, using our random test data. The result is shown in [Figure 9-3](#ch09.xhtml_mpl_add_axes).

##### Example 9-2\. A plot insert with figure.axes

```
fig = plt.figure(figsize=(8,4))
# --- Main Axes
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) 
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
# --- Inserted Axes
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' for green
ax.set_xticks([]); 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO5-1)

This selects the first column of our random NumPy y-data.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO5-2)

Removes the x ticks and labels from our embedded plot.

![dvpj 1003](assets/dvpj_1003.png)

###### Figure 9-3\. Inserted plot with figure.add_axes

Although `add_axes` gives us a lot of scope for fine-tuning the appearance of our charts, most of the time Matplotlib’s built-in grid-layout system makes life much easier.^([8](#ch09.xhtml_idm45252289668656)) The simplest option is to use `figure.subplots`, which allows you to specify row-column layouts of equal-sized plots. If you want a grid with different-sized plots, the `gridspec` module is your go-to.

Calling `subplots` without arguments returns a figure with single axes. This is closest in use to using the Pyplot state machine. [Example 9-3](#ch09.xhtml_mpl_3lines_custom_axes_code) shows the figure and axes equivalent to the `pyplot` demo in [Example 9-1](#ch09.xhtml_mpl_3lines_custom_code), producing the chart in [Figure 9-2](#ch09.xhtml_mpl_3lines_custom). Note the use of “setter” methods for `figure` and `axes`.

##### Example 9-3\. Plotting with single figure and axes

```
figure, ax = plt.subplots()
plots = ax.plot(x, y, label='')
figure.set_size_inches(8, 4)
ax.legend(plots, ('foo', 'bar', 'baz'), loc='best', framealpha=0.25,
prop={'size':'small', 'family':'monospace'})
ax.set_title('Random trends')
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
ax.grid(True)
figure.text(0.995, 0.01, u'\u00a9 Acme Designs 2021',
ha='right', va='bottom')
figure.tight_layout()
```

Calling `subplots` with arguments for number of rows (`nrows`) and columns (`ncols`) (as shown in [Example 9-4](#ch09.xhtml_mpl_subplots_code)) allows multiple plots to be placed on a grid layout (see the results in [Figure 9-4](#ch09.xhtml_mpl_subplots)). The call to `subplots` returns the figure and an array of axes, in row-column order. In the example, we specify one column so `axes` is a single array of three stacked axes. We make use of Python’s handy `zip` method to produce three dictionaries with line data. [`zip`](https://docs.python.org/3.3/library/functions.xhtml#zip) takes lists or tuples of length *n* and returns *n* lists, formed by matching the elements by order:

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

In the `for` loop, we use `enumerate` to supply an index `i`, which we use to select an axis by row, using our zipped `labelled_data` to provide the plot properties.

Note the shared x- and y-axes specified in the `subplots` call. This allows easy comparison of the three charts, particularly on the now normalized y-axis. To avoid redundant x labels, we only call `set_xlabel` on the last row, using Python’s handy negative indexing.

##### Example 9-4\. Using subplots

```
fig, axes = plt.subplots(
                    nrows=3, ncols=1, 
                    sharex=True, sharey=True, 
                    figsize=(8, 8))
labelled_data = zip(y.transpose(), 
                    ('foo', 'bar', 'baz'), ('b', 'g', 'r'))
fig.suptitle('Three Random Trends', fontsize=16)
for i, ld in enumerate(labelled_data):
    ax = axes[i]
    ax.plot(x, ld[0], label=ld[1], color=ld[2])
    ax.set_ylabel('Cum. sum')
    ax.legend(loc='upper left', framealpha=0.5,
              prop={'size':'small'})
axes[-1].set_xlabel('Date') 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO6-1)

Specifies a subplot grid of three rows by one column.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO6-2)

We want to share x- and y-axes, automatically adjusting limits for easy comparison.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO6-3)

Switch y to row-column and zip the line data, labels, and line colors together.

[![4](assets/4.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO6-4)

Labels the last of the shared x-axes.

Now that we’ve covered the two ways in which IPython and Matplotlib engage interactively, using the global state (accessed through `plt`) and the object-oriented API, let’s look at a few of the common plot types you’ll use to explore your datasets.

![dvpj 1004](assets/dvpj_1004.png)

###### Figure 9-4\. Three subplots

# Plot Types

As well as the line plot just demonstrated, Matplotlib has a number of plot types available. I’ll now demonstrate a few of the ones commonly used in exploratory data visualization.

## Bar Charts

The humble bar chart is a staple for a lot of visual data exploration. As with most of Matplotlib charts, there’s a good deal of customization possible. We’ll now run through a few variants to give you the gist.

The code in [Example 9-5](#ch09.xhtml_mpl_barchart_code) produces the bar chart in [Figure 9-5](#ch09.xhtml_mpl_barchart). Note that you have to specify your own bar and label locations. This kind of flexibility is beloved by hardcore Matplotlibbers and is pretty easy to get the hang of. Nevertheless, it’s the sort of thing that can get tedious. It’s trivial to write some helper methods here, and there are many libraries that wrap Matplotlib and make things a little more user-friendly. As we’ll see in [Chapter 10](#ch10.xhtml_chapter_pandas_exploring), Panda’s built-in Matplotlib-based plots are quite a bit simpler to use.

##### Example 9-5\. A simple bar chart

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data =   [3, 6, 10, 4]

bar_width = 0.5
xlocations = np.array(range(len(foo_data))) + bar_width 
plt.bar(xlocations, foo_data, width=bar_width)
plt.yticks(range(0, 12))
plt.xticks(xlocations, labels) 
plt.title("Prizes won by Fooland")
plt.gca().get_xaxis().tick_bottom()
plt.gca().get_yaxis().tick_left()
plt.gcf().set_size_inches((8, 4))
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO7-1)

Here we create the middle bar locations, two `bar_width`’s apart.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO7-2)

This places tick labels at the middle of the bars.

![dvpj 1005](assets/dvpj_1005.png)

###### Figure 9-5\. A simple bar chart

Bar charts with multiple groups are particularly useful. In [Example 9-6](#ch09.xhtml_mpl_barchart_multi_code), we add some more country data (for a mythical Barland) and use the `subplots` method to produce grouped bar charts (see [Figure 9-6](#ch09.xhtml_mpl_barchart_multi)). Once again we specify the bar locations manually, adding two bar groups—this time with `ax.bar`. Note that our axes’ x-limits are automatically rescaled in a sensible fashion, at increments of 0.5:

```
ax.get_xlim()
# Out: (-0.5, 3.5)
```

Use the respective setter methods (`set_xlim`, in this case) if autoscaling doesn’t achieve the desired look.

##### Example 9-6\. Creating a grouped bar chart

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]
bar_data = [8, 3, 6, 1]

fig, ax = plt.subplots(figsize=(8, 4))
bar_width = 0.4 
xlocs = np.arange(len(foo_data))
ax.bar(xlocs-bar_width, foo_data, bar_width,
       color='#fde0bc', label='Fooland') 
ax.bar(xlocs, bar_data, bar_width, color='peru', label='Barland')
#--- ticks, labels, grids, and title
ax.set_yticks(range(12))
ax.set_xticks(ticks=range(len(foo_data)))
ax.set_xticklabels(labels)
ax.yaxis.grid(True)
ax.legend(loc='best')
ax.set_ylabel('Number of prizes')
fig.suptitle('Prizes by country')
fig.tight_layout(pad=2) 
fig.savefig('mpl_barchart_multi.png', dpi=200) 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO8-1)

With a width of `1` for our two-bar groups, this bar width gives 0.1 bar padding.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO8-2)

Matplotlib supports standard HTML colors, taking hex values or a name.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO8-3)

We use the `pad` argument to specify padding around the figure as a fraction of the font size.

[![4](assets/4.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO8-4)

This saves the figure at the high resolution of 200 dots per inch.

![dvpj 1006](assets/dvpj_1006.png)

###### Figure 9-6\. Grouped bar charts

It’s often useful to use horizontal bars, particularly if there are a lot of them and/or you are using tick labels, which are likely to run into one another if placed on the same line. Turning [Figure 9-6](#ch09.xhtml_mpl_barchart_multi) on its side is easy enough, requiring only that we replace the `bar` method with its horizontal counterpart `barh` and switch the axis labels and limits (see [Figure 9-7](#ch09.xhtml_mpl_barchart_multi_h)).

##### Example 9-7\. Converting [Example 9-6](#ch09.xhtml_mpl_barchart_multi_code) to horizontal bars

```
# ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label='Fooland') 
ax.barh(ylocs, bar_data, bar_width, color='peru', label='Barland')
# --- labels, grids and title, then save
ax.set_xticks(range(12)) 
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
# ...
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO9-1)

To create a horizontal bar chart, we use `barh` in place of `bar`.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO9-2)

A horizontal chart necessitates swapping the horizontal and vertical axes.

![dvpj 1007](assets/dvpj_1007.png)

###### Figure 9-7\. Turning the bars on their side

Stacked bars are easy to achieve in Matplotlib.^([9](#ch09.xhtml_idm45252288485616)) [Example 9-8](#ch09.xhtml_mpl_barchart_multi_stack_code) converts [Figure 9-6](#ch09.xhtml_mpl_barchart_multi) to a stacked form; [Figure 9-8](#ch09.xhtml_mpl_barchart_multi_stack) shows the result. The trick is to use the bottom argument to `bar` to set the bottom of the raised bars as the top of the previous group.

##### Example 9-8\. Converting [Example 9-6](#ch09.xhtml_mpl_barchart_multi_code) to stacked bars

```
# ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc', 
       label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='peru',    
       label='Barland', bottom=foo_data)
# --- labels, grids and title, then save
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
# ...
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO10-1)

The `foo_data` and `bar_data` bar groups share the same x-locations.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO10-2)

The bottom of the `bar_data` group is the top of the `foo_data`, providing stacked bars.

![dvpj 1008](assets/dvpj_1008.png)

###### Figure 9-8\. Stacked bar chart

## Scatter Plots

Another useful chart is the scatter plot, which takes 2D arrays of points with options for point size, color, and more.

[Example 9-9](#ch09.xhtml_mpl_scatter_code) shows the code for a quick scatter plot, using Matplotlib autoscaling for x and y limits. We create a noisy line by adding normally distributed random numbers (sigma of 10). [Figure 9-9](#ch09.xhtml_mpl_scatterplot) shows the resulting chart.

##### Example 9-9\. A simple scatter plot

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient 
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) 

fig.suptitle('A Simple Scatterplot')
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO11-1)

`randn` gives normally distributed random numbers, which we scale to be within 0 and 10 and to which we then add an x-dependent value.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO11-2)

The equally sized x and y arrays provide the point coordinates.

![dvpj 1009](assets/dvpj_1009.png)

###### Figure 9-9\. A simple scatter plot

We can adjust the size and color of individual points by passing an array of marker sizes and color indices to the current default colormap. One thing to note, which can be confusing, is that we are specifying the area of the markers’ bounding boxes, not the circles’ diameters. This means if we want points to double the diameter of the circles, we must increase the size by a factor of four.^([10](#ch09.xhtml_idm45252288197440)) In [Example 9-10](#ch09.xhtml_mpl_scatter_sc_code), we add size and color information to our simple scatter plot, producing [Figure 9-10](#ch09.xhtml_mpl_scatter_sc).

##### Example 9-10\. Adjusting point size and color

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
colors = np.random.rand(num_points) 
size = np.pi * (2 + np.random.rand(num_points) * 8) ** 2 
ax.scatter(x, y, s=size, c=colors, alpha=0.5) 
fig.suptitle('Scatterplot with Color and Size Specified')
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO12-1)

This produces 100 random color values between 0 and 1 for the default colormap.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO12-2)

We use the power notation `**` to square values between 2 and 10, the width range for our markers.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO12-3)

We use the `alpha` argument to make our markers half-transparent.

![dvpj 1010](assets/dvpj_1010.png)

###### Figure 9-10\. Adjusting point size and color

# Matplotlib Colormaps

Matplotlib has a huge variety of colormaps available, the choice of which can significantly improve the quality of your visualization. See [the colormap docs](https://matplotlib.org/stable/tutorials/colors/colormaps.xhtml) for details.

### Adding a regression line

A regression line is a simple predictive model of the correlation between two variables, in this case the x and y coordinates of our scatter plot. The line is essentially a best fit through the points of the plot, and adding one to a scatter plot is a useful dataviz technique and a good way to demo Matplotlib, NumPy interaction.

In [Example 9-11](#ch09.xhtml_mpl_scatter_regression_code) NumPy’s very useful `polyfit` function is used to generate the gradient and constant of a best-fit line for the points defined by the x and y arrays. We then plot this line on the same axes as the scatter plot (see [Figure 9-11](#ch09.xhtml_mpl_scatter_regression)).

##### Example 9-11\. Scatter plot with regression line

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y)
m, c = np.polyfit(x, y ,1) 
ax.plot(x, m*x + c) 
fig.suptitle('Scatterplot With Regression-line')
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO13-1)

We use NumPy’s `polyfit` in 1D to get a line gradient (`m`) and constant (`c`) for a best-fit line through our random points.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO13-2)

Use the gradient and constant to plot a line on the scatter plot’s axes (`y` = `mx` + `c`).

![dvpj 1011](assets/dvpj_1011.png)

###### Figure 9-11\. Scatter plot with regression line

It’s generally a good idea to plot confidence intervals when doing line regression. This gives an idea of how reliable the line fit is, based on the number and distribution of the points. Confidence intervals can be achieved with Matplotlib and NumPy, but it is a little awkward. Luckily, there is a library built on Matplotlib that has extra, specialized functions for statistical analysis and data visualization and, in the opinion of many, looks a lot better than Matplotlib’s defaults. That library is Seaborn, which we are going to take a quick look at now.

# Seaborn

There are a number of libraries that wrap the powerful plotting abilities of Matplotlib in a more user-friendly guise^([11](#ch09.xhtml_idm45252287805936)) and, as important for us data visualizers, play nicely with Pandas:

*   [*Bokeh*](http://bokeh.pydata.org/en/latest/) is an interactive visualization library with the Web in mind, producing browser-rendered output and therefore playing very nicely with IPython Notebook. It’s a great achievement, with a design philosophy similar to D3’s.^([12](#ch09.xhtml_idm45252287803536))

But for the kind of interactive, exploratory dataviz necessary to get a feel for your data and suggest visualizations, I recommend [Seaborn](http://stanford.edu/~mwaskom/software/seaborn/index.xhtml). Seaborn extends Matplotlib with some powerful statistical plots and is well integrated with the PyData stack, playing nicely with NumPy, Pandas, and the statistical routines found in Scipy and [Statsmodels](http://statsmodels.sourceforge.net/stable/).

One of the nice things about Seaborn is that it doesn’t hide the Matplotlib API, allowing you to tweak your charts with Matplotlib’s extensive tools. In this sense, it’s not a replacement for Matplotlib and the relevant skills, but a very impressive extension.

To work with Seaborn, simply extend your standard Matplotlib imports:

```
import numpy as np
import pandas as pd
import seaborn as sns # relies on matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib provides a number of plotting styles which can be invoked by calling a `use` method with a style key. Let’s set the current style to Seaborn’s default, which will provide a subtle gray grid to the charts:

```
matplotlib.style.use('seaborn')
```

You can checkout all available styles and their visual effects [here](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.xhtml).

Many of Seaborn’s functions are designed to accept a Pandas `DataFrame`, allowing you to specify, for example, the column values describing 2D scattered points. Let’s take our existing x and y arrays from [Example 9-9](#ch09.xhtml_mpl_scatter_code) and use them to make some dummy data.

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

We now have some `data` with columns of x (`'dummy_x'`) and y (`'dummy_y'`) values. [Example 9-12](#ch09.xhtml_mpl_scatter_seaborn_code) demonstrates the use of Seaborn’s dedicated linear regression plot `lmplot`, which produces the chart in [Figure 9-12](#ch09.xhtml_mpl_scatter_seaborn). Note that for some Seaborn plots, to adjust figure size we pass a size (height) in inches and an aspect ratio (width/height). Note also that Seaborn shares `pyplot`’s global context.

##### Example 9-12\. Linear regression plot with Seaborn

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y', 
           height=4, aspect=2) 
plt.tight_layout() 
plt.savefig('mpl_scatter_seaborn.png') 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO14-1)

The `x` and `y` arguments specify the column names of the `DataFrame` data which define the coordinates of the plot points.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO14-2)

To set figure size, we provide the height in inches and an aspect ratio of width/height.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO14-3)

Seaborn shares the `pyplot` global context, allowing you to save its plots as you would Matplotlib’s.

![dvpj 1012](assets/dvpj_1012.png)

###### Figure 9-12\. Linear regression plot with Seaborn

As you would expect from a library that places an emphasis on attractive-looking plots, Seaborn allows a lot of visual customization. Let’s make a few changes to the look of [Figure 9-12](#ch09.xhtml_mpl_scatter_seaborn) and adjust the confidence interval to the [standard error](https://en.wikipedia.org/wiki/Standard_error) estimate of 68% (see [Figure 9-13](#ch09.xhtml_mpl_scatter_seaborn_custom) for the result):

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"}, 
           line_kws={"linewidth": 2, "linestyle":'--', 
                     "color": "seagreen"},
           markers='D', 
           ci=68) 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO15-1)

Provide the scatter plot component’s keyword arguments, setting our points’ color to slate gray.

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO15-2)

Provide the line plot component’s keyword arguments, setting line width and style.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO15-3)

Sets the plot markers to diamonds using Matplotlib marker code *D*.

[![4](assets/4.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO15-4)

We set a confidence interval of 68%, the standard error estimate.

![dvpj 1013](assets/dvpj_1013.png)

###### Figure 9-13\. Customizing the Seaborn scatter plot

Seaborn offers a number of useful plots beyond Matplotlib’s basic set. Let’s take a look at one of the most interesting, using Seaborn’s `FacetGrid` to plot reflections of multidimensional data.

## FacetGrids

Often referred to as “lattice” or “trellis” plotting, the ability to draw multiple instances of the same plot on different subsets of your dataset is a good way to get a bird’s-eye view of your data. Large amounts of information can be presented in one plot, and relationships between the different dimensions can be quickly apprehended. This technique is related to the [small multiples](https://en.wikipedia.org/wiki/Small_multiple) popularized by Edward Tufte.

`FacetGrid`s require the data to be in the form of a Pandas `DataFrame` (see [“The DataFrame”](#ch07.xhtml_pandas_objects)) and in a form referred to by Hadley Whickam, creator of ggplot, as “tidy,” meaning each column in the `DataFrame` should be a variable and each row an observation.

Let’s use Tips, one of Seaborn’s test datasets,^([13](#ch09.xhtml_idm45252287402896)) to show a `FacetGrid` in action. Tips is a small set of data showing the distribution of tips by various dimensions, such as day of the week or whether the customer was a smoker. First let’s load our Tips dataset into a Pandas `DataFrame` using the `load_dataset` method:

```
In [0]: tips = sns.load_dataset('tips')
Out[0]:
     total_bill   tip     sex smoker   day    time  size
0         16.99  1.01  Female     No   Sun  Dinner     2
1         10.34  1.66    Male     No   Sun  Dinner     3
2         21.01  3.50    Male     No   Sun  Dinner     3
3         23.68  3.31    Male     No   Sun  Dinner     2
...
```

To create a `FacetGrid`, we specify the `tips` `DataFrame` and a column of interest, such as the smoking status of the customer. This column will be used to create our plot groups; in this case, `'smoker=Yes'` and `'smoker=No'`. We then use the grid’s `map` method to create multiple scatter plots of tip size against total bill.

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip") 
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO16-1)

`map` takes a plot class, in this case `scatter`, and two (`tips`) dimensions required for this scatter plot.

This produces the two scatter plots shown in [Figure 9-14](#ch09.xhtml_mpl_facetgrid_1), one for each smoker status, with tips and total bills correlated.

![dvpj 1014](assets/dvpj_1014.png)

###### Figure 9-14\. A Seaborn FacetGrid using scatter plots

We can include another dimension of the `tips` data by specifying the marker to be used in our scatter plots. Let’s make it a red diamond for females and a blue square for males:

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]}, 
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO17-1)

Adds a marker color (`hue`) for the `sex` dimension with diamond (`D`) and square (`s`) shapes, and uses our color palette (`pal`) to make them red and blue.

![dvpj 1015](assets/dvpj_1015.png)

###### Figure 9-15\. Scatter plot with diamond and square markers for sex

We can use rows as well as columns to create subsets of the data by dimension. Combining the two allows, with the help of a `regplot`,^([14](#ch09.xhtml_idm45252287126912)) five dimensions to be explored:

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time", 
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO18-1)

Adds a time row to separate tips by lunch and dinner.

[Figure 9-16](#ch09.xhtml_mpl_facetgrid_tips3) shows four `regplot`s producing a linear-regression model fit with confidence intervals for Female and Male hue-groups. The plot titles show the data subset being used, each row having the same time and smoker status.

![dvpj 1016](assets/dvpj_1016.png)

###### Figure 9-16\. Visualizing five dimensions

We can achieve the same effect using the `lmplot` we saw in [Example 9-12](#ch09.xhtml_mpl_scatter_seaborn_code), which wraps the functionality of `FacetGrid` and `regplot` for convenience. The following code produces [Figure 9-16](#ch09.xhtml_mpl_facetgrid_tips3).

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",\
markers=["D", "s"], 
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO19-1)

Note the use of a `markers` keyword as opposed to the `kws_hue` dictionary we used with the `FacetGrid` plot.

`lmplot` offers a nice shortcut to producing `FacetGrid` `regplot`s, but `FacetGrid`’s `map` allows you to use the full panoply of Seaborn and Matplotlib charts to create plots on dimensional subsets. It’s a very powerful technique and a great way to drill down into your data.

## Pairgrids

Pairgrids are another rather cool Seaborn plot type that provide a way to quickly assess multidimensional data. Unlike with `FacetGrid`s, you don’t divide the dataset into subsets that are then compared by designated dimensions. With Pairgrids, the dataset’s dimensions are all compared pair-wise in a square grid. By default all dimensions are compared, but you can specify which ones get plotted by providing a list to the `vars` parameter when declaring the Pairgrid.^([15](#ch09.xhtml_idm45252286798704))

Let’s demonstrate the utility of this pair-wise comparison by using the classic Iris dataset, showing some vital statistics for a set containing members of three Iris species. First we’ll load the example dataset:

```
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
   sepal_length sepal_width  petal_length  petal_width  species
0           5.1         3.5           1.4          0.2   setosa
1           4.9         3.0           1.4          0.2   setosa
2           4.7         3.2           1.3          0.2   setosa
...
```

To capture the relationship between petal and sepal dimensions by species, we first create a `PairGrid` object, set its hue to `species`, and then use its mapping methods to create plots on and off the diagonal of the pair-wise grid, producing the charts in [Figure 9-17](#ch09.xhtml_mpl_pairgrid_iris).

```
sns.set_theme(font_scale=1.5) 
g = sns.PairGrid(iris, hue="species") 
g.map_diag(plt.hist) 
g.map_offdiag(plt.scatter) 
g.add_legend();
```

[![1](assets/1.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO20-1)

Tweaks the font size using Seaborn’s `set_theme` method (see [here](https://seaborn.pydata.org/generated/seaborn.set_theme.xhtml#seaborn.set_theme) to see the full list of available tweaks).

[![2](assets/2.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO20-2)

Sets the markers and subbars to be colored by species.

[![3](assets/3.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO20-3)

Places histograms of the species’ dimensions on the grid’s diagonal.

[![4](assets/4.png)](#ch09.xhtml_co_visualizing_data_with_matplotlib_CO20-4)

Uses standard scatter plots to compare the dimensions of the diagonal.

As you can see in [Figure 9-17](#ch09.xhtml_mpl_pairgrid_iris), a few lines of Seaborn goes a long way in creating a richly informative set of plots correlating the different Iris metrics. This plot is known as a [scatter-plot matrix](http://bit.ly/1XuexDu) and is a great way of finding linear correlations between pairs of variables in a multivariate set. As it stands, there is redundancy in the grid: for example, plots for `sepal_width-petal_length` and `petal_length-septal_width`. `PairGrid` gives you the opportunity to use the redundant plots above or below the main diagonal to provide a different reflection of the data. Check out some of the examples [at the Seaborn docs](http://stanford.io/1YydS2V) for more info.^([16](#ch09.xhtml_idm45252286608192))

I’ve covered a few of the Seaborn plots in this section, and you’ll be seeing a few more when we explore our Nobel Prize dataset in the next chapter. But Seaborn has a lot of other very handy and very powerful plotting tools, mainly of a statistical nature. For further investigation, I’d recommend starting with the [main Seaborn documentation](http://stanford.io/28L8ezk). There are some nice examples, a well-documented API, and some good tutorials that should complement what you’ve learned in this chapter.

![dvpj 1017](assets/dvpj_1017.png)

###### Figure 9-17\. Pairgrid summation of Iris measures

# Summary

This chapter introduced Matplotlib, Python’s plotting powerhouse. It’s a big, mature library with lots of documentation and an active community. If you have a particular customization in mind, chances are there’s an example out there somewhere. I’d recommend firing up a [Jupyter Notebook](http://jupyter.org) and playing around with a dataset.

We saw how Seaborn extends Matplotlib with some useful statistical methods and that it has what many consider to be superior aesthetics. It also allows access to the Matplotlib figure and axes internals, allowing full customization if required.

In the next chapter we’ll use Matplotlib along with Pandas to explore our freshly scraped and cleaned Nobel dataset. We’ll use some of the plot types demonstrated in this chapter and see a few useful new ones.

^([1](#ch09.xhtml_idm45252290762816-marker)) If you have errors trying to start a GUI session, try changing the backend setting (e.g., if using OS X and `%matplotlib qt` doesn’t work, try `%matplotlib osx`).

^([2](#ch09.xhtml_idm45252290742576-marker)) IPython has a large number of such functions to enable a whole slew of useful extras to the vanilla Python interpreter. Check them out [on the IPython website](https://ipython.org/ipython-doc/dev/interactive/tutorial.xhtml).

^([3](#ch09.xhtml_idm45252290710160-marker)) This was inspired by [Matlab](http://uk.mathworks.com/products/matlab/).

^([4](#ch09.xhtml_idm45252290272080-marker)) See [the docs](https://matplotlib.org/stable/api/font_manager_api.xhtml) for more details.

^([5](#ch09.xhtml_idm45252290250080-marker)) See [the Matplotlib website](http://bit.ly/1YyaMMr) for details.

^([6](#ch09.xhtml_idm45252289959696-marker)) As well as providing many formats, it also understands [LaTex](https://www.latex-project.org/) math mode, which means you can use mathematical symbols in the titles, legends, and the like. This is one of the reasons Matplotlib is much beloved by academics, as it is quite capable of journal-quality images.

^([7](#ch09.xhtml_idm45252289924640-marker)) More details are available on the [Matplotlib website](https://matplotlib.org/stable/tutorials/intermediate/tight_layout_guide.xhtml).

^([8](#ch09.xhtml_idm45252289668656-marker)) The handy `tight_layout` option assumes grid-layout subplots.

^([9](#ch09.xhtml_idm45252288485616-marker)) It’s questionable whether stacked bar charts are a particularly good way of appreciating groups of data. See [Solomon Messing’s blog](https://solomonmg.github.io/post/whento-use-stacked-barcharts/) for a nice discussion and one example of “good” use.

^([10](#ch09.xhtml_idm45252288197440-marker)) Setting marker size, rather than width or radius, is actually a good default, making it proportional to whatever value we are trying to reflect.

^([11](#ch09.xhtml_idm45252287805936-marker)) It’s generally agreed that Matplotlib’s defaults aren’t that great and making them better is an easy win for any wrapper.

^([12](#ch09.xhtml_idm45252287803536-marker)) Both D3 and Bokeh tip their hats to the classic visualization text, Leland Wilkinson’s *The Grammar of Graphics* (Springer).

^([13](#ch09.xhtml_idm45252287402896-marker)) Seaborn has a number of handy datasets, which you can find [on GitHub](https://github.com/mwaskom/seaborn-data).

^([14](#ch09.xhtml_idm45252287126912-marker)) `regplot` is equivalent to `lmplot`, used in [Example 9-12](#ch09.xhtml_mpl_scatter_seaborn_code). The latter combines `regplot` and `FacetGrid` for convenience.

^([15](#ch09.xhtml_idm45252286798704-marker)) There are also `x_vars` and `y_vars` parameters enabling you to specify nonsquare grids.

^([16](#ch09.xhtml_idm45252286608192-marker)) For the curious, there’s a D3 example which builds a scatter-plot matrix at the [bl.ocks.org site](https://bl.ocks.org/mbostock/3213173).

# Chapter 10\. Exploring Data with Pandas

In the previous chapter, we cleaned the Nobel Prize dataset that we scraped from Wikipedia in [Chapter 5](#ch05.xhtml_chapter_heavy_scraping). Now it’s time to start exploring our shiny new dataset, looking for interesting patterns, stories to tell, and anything else that could form the basis for an interesting visualization.

First off, let’s try to clear our minds and take a long, hard look at the data to hand to get a broad idea of the visualizations suggested. [Example 10-1](#ch10.xhtml_explore_JSON) shows the form of the Nobel dataset, with categorical, temporal, and geographical data.

##### Example 10-1\. Our cleaned Nobel Prize dataset

```
[{
 'category': u'Physiology or Medicine',
 'date_of_birth': u'8 October 1927',
 'date_of_death': u'24 March 2002',
 'gender': 'male',
 'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'name': u'C\xe9sar Milstein',
 'country': u'Argentina',
 'place_of_birth': u'Bah\xeda Blanca ,  Argentina',
 'place_of_death': u'Cambridge , England',
 'year': 1984,
 'born_in': NaN
 },
 ...
 }]
```

The data in [Example 10-1](#ch10.xhtml_explore_JSON) suggests a number of *stories* we might want to investigate, among them:

*   Gender disparities among the prize winners

*   National trends (e.g., which country has most prizes in Economics)

*   Details about individual winners, such as their average age on receiving the prize or life expectancy

*   Geographical journey from place of birth to adopted country using the `born_in` and `country` fields

These investigative lines form the basis for the coming sections, which will probe the dataset by asking questions of it, such as “How many women other than Marie Curie have won the Nobel Prize for Physics?,” “Which countries have the most prizes per capita rather than absolute?,” and “Is there a historical trend to prizes by nation, a changing of the guard from old (science) world (big European nations) to new (US and upcoming Asians)?” Before beginning our explorations, let’s ready our tools and load our Nobel Prize dataset.

# Starting to Explore

To start our exploration, let’s fire up a Jupyter notebook from the command line:

```
$ jupyter notebook
```

We’ll use the *magic* `matplotlib` command to enable inline plotting:

```
%matplotlib inline
```

Then import the standard set of data exploration modules:

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

Now we’ll make a few adjustments to the plotting parameters and the general look and feel of the charts. Make sure to change the style *before* adjusting figure sizes, fonts and the rest:

```
matplotlib.style.use('seaborn') 

plt.rcParams['figure.figsize'] = (8, 4) 
plt.rcParams['font.size'] = '12'
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO1-1)

We’ll use the seaborn theming for our charts, arguably more attractive than Matplotlib’s default.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO1-2)

Sets the default plotting size to eight inches by four.

At the end of [Chapter 8](#ch08.xhtml_chapter_cleaning), we saved our clean dataset as a `json` file. Let’s load the clean data into a Pandas `DataFrame`, ready to begin exploring.

```
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

Let’s get some basic information about our dataset’s structure:

```
df.info()

&lt;class 'pandas.core.frame.DataFrame'&gt;
RangeIndex: 858 entries, 0 to 857
Data columns (total 13 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   category        858 non-null    object
 1   country         858 non-null    object
 2   date_of_birth   858 non-null    datetime64[ns, UTC]
 3   date_of_death   559 non-null    datetime64[ns, UTC]
 4   gender          858 non-null    object
 5   link            858 non-null    object
 6   name            858 non-null    object
 7   place_of_birth  831 non-null    object
 8   place_of_death  524 non-null    object
 9   text            858 non-null    object
 10  year            858 non-null    int64
 11  award_age       858 non-null    int64
 12  born_in         102 non-null    object
dtypes: datetime64[ns, UTC](2), int64(2), object(9)
memory usage: 87.3+ KB
```

Note that our dates of birth and death columns have the standard Pandas datatype of `object`. In order to make date comparisons, we’ll need to convert those to the datetime type, `datetime64`. We can use Pandas’ [`to_datetime`](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.to_datetime.xhtml) method to achieve this conversion:

```
df.date_of_birth = pd.to_datetime(df.date_of_birth)
df.date_of_death = pd.to_datetime(df.date_of_death)
```

Running `df.info()` should now show two datetime columns:

```
df.info()

...
date_of_birth     858 non-null datetime64[ns, UTC] 
date_of_death     559 non-null datetime64[ns, UTC]
...
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO2-1)

[UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) is the primary time standard by which the world regulates clocks and time. It’s almost always desirable to work to this standard.

`to_datetime` usually works without needing extra arguments, but it’s worth checking the converted columns to make sure. In the case of our Nobel Prize dataset, everything checks out.

# Plotting with Pandas

Both Pandas `Series` and `DataFrame`s have integrated plotting, which wraps the most common Matplotlib charts, a few of which we explored in the last chapter. This makes it easy to get quick visual feedback as you interact with your `DataFrame`. And if you want to visualize something a little more complicated, the Pandas containers will play nicely with vanilla Matplotlib. You can also adapt the plots produced by Pandas using standard Matplotlib customizations.

Let’s look at an example of Pandas’ integrated plotting, starting with a basic plot of gender disparity in Nobel Prize wins. Notoriously, the Nobel Prize has been distributed unequally among the sexes. Let’s get a quick feel for that disparity by using a bar plot on the *gender* category. [Example 10-2](#ch10.xhtml_explore_gender_code) produces [Figure 10-1](#ch10.xhtml_explore_gender), showing the huge difference, with men receiving 811 of the 858 prizes in our dataset.

##### Example 10-2\. Using Pandas’ integrated plotting to see gender disparities

```
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![dvpj 1101](assets/dvpj_1101.png)

###### Figure 10-1\. Prize counts by gender

In [Example 10-2](#ch10.xhtml_explore_gender_code), the `Series` produced by the gender group’s `size` method has its own integrated `plot` method, which turns the raw numbers into a chart:

```
by_gender.size()
Out:
gender
female     47
male      811
dtype: int64
```

In addition to the default line plot, the Pandas `plot` method takes a `kind` argument to select among other possible plots. Among the more commonly used are:

*   `bar` or `barh` (*h* for horizontal) for bar plots

*   `hist` for a histogram

*   `box` for a box plot

*   `scatter` for scatter plots

You can find a full list of Pandas’ integrated plots [in the docs](http://pandas.pydata.org/pandas-docs/stable/visualization.xhtml#other-plots) as well as some Pandas plotting functions that take `DataFrame`s and `Series` as arguments.

Let’s extend our investigation into gender disparities and start extending our plotting know-how.

# Gender Disparities

Let’s break down the gender numbers shown in [Figure 10-1](#ch10.xhtml_explore_gender) by category of prize. Pandas’ `groupby` method can take a list of columns to group by, with each group being accessed by multiple keys.

```
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']] 
Out:
                       name  year
269    Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO3-1)

Gets a group using a `category` and `gender` key.

Using the `size` method to get the size of these groups returns a `Series` with a `MultiIndex` that labels the values by both category and gender:

```
by_cat_gen.size()
Out:
category                gender
Chemistry               female      4
                        male      167
Economics               female      1
                        male       74
...
Physiology or Medicine  female     11
                        male      191
dtype: int64
```

We can plot this multi-indexed `Series` directly, using `hbar` as the `kind` argument to produce a horizontal bar chart. This code produces [Figure 10-2](#ch10.xhtml_explore_cat_gen):

```
by_cat_gen.size().plot(kind='barh')
```

![dvpj 1102](assets/dvpj_1102.png)

###### Figure 10-2\. Plotting multikey groups

[Figure 10-2](#ch10.xhtml_explore_cat_gen) is a little crude and makes comparing gender disparities harder than it should be. Let’s go about refining our charts to make those disparities clearer.

## Unstacking Groups

[Figure 10-2](#ch10.xhtml_explore_cat_gen) isn’t the easiest chart to read, even were we to improve the sorting of the bars. Handily, Pandas `Series` have a cool `unstack` method that takes the multiple indices—in this case, gender and category—and uses them as columns and indices, respectively, to create a new `DataFrame`. Plotting this `DataFrame` gives a much more usable plot, as it compares prize wins by gender. The following code produces [Figure 10-3](#ch10.xhtml_explore_cat_gen_unstack):

```
by_cat_gen.size().unstack().plot(kind='barh')
```

![dvpj 1103](assets/dvpj_1103.png)

###### Figure 10-3\. Unstacked Series of group sizes

Let’s improve [Figure 10-3](#ch10.xhtml_explore_cat_gen_unstack) by ordering the bar groups by number of female winners (low to high) and adding a total winners bar group for comparison. [Example 10-3](#ch10.xhtml_explore_cat_gen_sort_code) produces the chart in [Figure 10-4](#ch10.xhtml_explore_cat_gen_sort).

##### Example 10-3\. Sorting and summing our gender groups

```
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz['total'] = cat_gen_sz.sum(axis=1) 
cat_gen_sz = cat_gen_sz.sort_values(by='female', ascending=True) 
cat_gen_sz[['female', 'total', 'male']].plot(kind='barh')
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO4-1)

Sums the male and female totals. The `axis` argument is `0` for index sum, `1` for columns.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO4-2)

Sorts the rows using the `female` field, from low to high.

![dvpj 1104](assets/dvpj_1104.png)

###### Figure 10-4\. Bars ordered by number of female winners

Ignoring Economics, a recent and contentious addition to the Nobel Prize categories, [Figure 10-4](#ch10.xhtml_explore_cat_gen_sort) shows that the largest discrepancy in the number of male and female prize winners is in Physics, with only two female winners. Let’s remind ourselves who they are:

```
df[(df.category == 'Physics') & (df.gender == 'female')]\
    [['name', 'country','year']]

Out:
                       name    country  year
269    Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie         Poland  1903
```

While most people will have heard of Marie Curie, who is actually one of the four illustrious winners of two Nobel Prizes, few have heard of Maria Goeppert-Mayer.^([1](#ch10.xhtml_idm45252285418560)) This ignorance is surprising, given the drive to encourage women into science. I would want my visualization to enable people to discover and learn a little about Maria Goeppert-Mayer.

## Historical Trends

It would be interesting to see if there has been any increase in female prize allocation in recent years. One way to visualize this would be as grouped bars over time. Let’s run up a quick plot, using `unstack` as in [Figure 10-3](#ch10.xhtml_explore_cat_gen_unstack) but using the year and gender columns.

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

[Figure 10-5](#ch10.xhtml_explore_year_gen), the hard-to-read plot produced, is only functional. The trend of female prize distributions can be observed, but the plot has many problems. Let’s use Matplotlib’s and Pandas’ eminent flexibility to fix them.

![dvpj 1105](assets/dvpj_1105.png)

###### Figure 10-5\. Prizes by year and gender

The first thing we need to do is reduce the number of x-axis labels. By default, Matplotlib will label each bar or bar group of a bar plot, which in the case of our hundred years of prizes creates a mess of labels. What we need is the ability to thin out the number of axis labels as desired. There are various ways to do this in Matplotlib; I’ll demonstrate the one I’ve found to be most reliable. It’s the sort of thing you’re going to want to reuse, so it makes sense to stick it in a dedicated function. [Example 10-4](#ch10.xhtml_explore_thin_axis) shows a function to reduce the number of ticks on our x-axis.

##### Example 10-4\. Reducing the number of x-axis labels

```
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ Thin x-ticks and adjust rotation """
    ticks = ax.xaxis.get_ticklocs() 
    ticklabels = [l.get_text()\
                  for l in ax.xaxis.get_ticklabels()] 
    ax.xaxis.set_ticks(ticks[::tick_gap]) 
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],\ 
                            rotation=rotation) 
    ax.figure.show()
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO5-1)

Gets the existing locations and labels of the x-ticks, currently one per bar.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO5-3)

Sets the new tick locations and labels at an interval of `tick_gap` (default `10`).

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO5-5)

Rotates the labels for readability, by default on an upward diagonal.

As well as needing to reduce the number of ticks, the x-axis in [Figure 10-5](#ch10.xhtml_explore_year_gen) has a discontinuous range, missing the years 1939–1945 of WWII, during which no Nobel Prizes were presented. We want to see such gaps, so we need to set the x-axis range manually to include all years from the start of the Nobel Prize to the current day.

The current unstacked group sizes use an automatic year index:

```
by_year_gender = df.groupby(['year', 'gender'])
by_year_gender.size().unstack()
Out:
gender  female  male
year
1901       NaN     6.0
1902       NaN     7.0
...
2014         2.0    11.0
[111 rows x 2 columns]
```

In order to see any gaps in the prize distribution, all we have to do is reindex this `Series` with one containing the full range of years:

```
new_index = pd.Index(np.arange(1901, 2015), name='year') 
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
  .reindex(new_index) 
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO6-1)

Here we create a full-range index named `year`, covering all the Nobel Prize years.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO6-2)

We replace our discontinuous index with the new continuous one.

Another problem with [Figure 10-5](#ch10.xhtml_explore_year_gen) is the excessive number of bars. Although we do get male and female bars side by side, it looks messy and has aliasing artifacts too. It’s better to have dedicated male and female plots but stacked so as to allow easy comparison. We can achieve this using the subplotting method we saw in [“Axes and Subplots”](#ch09.xhtml_mpl_axes_subplots), using the Pandas data but customizing the plot using our Matplotlib know-how. [Example 10-5](#ch10.xhtml_explore_year_gen_stack_code) shows how to do this, producing the plot in [Figure 10-6](#ch10.xhtml_explore_year_gen_stack).

##### Example 10-5\. Stacked gender prizes by year

```
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])

year_gen_sz = by_year_gender.size().unstack().reindex(new_index)

fig, axes = plt.subplots(nrows=2, ncols=1, 
            sharex=True, sharey=True, figsize=(16, 8)) 

ax_f = axes[0]
ax_m = axes[1]

fig.suptitle('Nobel Prize-winners by gender', fontsize=16)

ax_f.bar(year_gen_sz.index, year_gen_sz.female) 
ax_f.set_ylabel('Female winners')

ax_m.bar(year_gen_sz.index, year_gen_sz.male)
ax_m.set_ylabel('Male winners')

ax_m.set_xlabel('Year')
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO7-1)

Creates two axes, on a two (row) by one (column) grid.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO7-2)

We’ll share the x- and y-axes, which will make comparisons between the two plots sensible.

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO7-3)

We provide the axis’s bar chart (`bar`) method with the continuous year index and the unstacked gender columns.

![dvpj 1106](assets/dvpj_1106.png)

###### Figure 10-6\. Prizes by year and gender, on two stacked axes

So the take-home from our investigation into gender distributions is that there is a huge discrepancy but, as shown by [Figure 10-6](#ch10.xhtml_explore_year_gen_stack), a slight improvement in recent years. Moreover, with Economics being an outlier, the difference is greatest in the sciences. Given the fairly small number of female prize winners, there’s not a lot more to be seen here.

Let’s now take a look at national trends in prize wins and see if there are any interesting nuggets for visualization.

# National Trends

The obvious starting point in looking at national trends is to plot the absolute number of prize winners. This is easily done in one line of Pandas, broken up here for ease of reading:

```
df.groupby('country').size().order(ascending=False)\
        .plot(kind='bar', figsize=(12,4))
```

This produces [Figure 10-7](#ch10.xhtml_explore_nat_abs), showing the United States with the lion’s share of prizes.

The absolute number of prizes will be bound to favor countries with large populations. Let’s look at a fairer comparison, visualizing prizes per capita.

![dvpj 1107](assets/dvpj_1107.png)

###### Figure 10-7\. Absolute prize wins by country

## Prize Winners per Capita

The absolute number of prize winners is bound to favor larger countries, which raises the question, how do the numbers stack up if we account for population sizes? In order to test prize haul per capita, we need to divide the absolute prize numbers by population size. In [“Getting Country Data for the Nobel Dataviz”](#ch04.xhtml_country_data), we downloaded some country data from the Web and stored it to MongoDB. Let’s retrieve it now and use it to produce a plot of prizes relative to population size.

First let’s get the national group sizes, with country names as index labels:

```
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...
```

Now let’s load our country data into a `DataFrame` and remind ourselves of the data it contains:

```
df_countries = pd.read_json('data/winning_country_data.json',\
                            orient='index')

df_countries.loc['Japan'] # coutries indexed by name

Out:
gini                   38.1
name                  Japan
alpha3Code              JPN
area               377930.0
latlng        [36.0, 138.0]
capital               Tokyo
population        127080000
Name: Japan, dtype: object
```

Our country dataset is already indexed to its `name` column. If we add to it the `ngsz` national group-size `Series`, which also has a country name index, the two will combine on the shared indices, giving our country data a new `nobel_wins` column. We can then use this new column to create a `nobel_wins_per_capita` by dividing it by population size:

```
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

We now need only sort the `df_countries` `DataFrame` by its new `nobel_wins_per_cap` column and plot the Nobel Prize wins per capita, producing [Figure 10-8](#ch10.xhtml_explore_per_cap).

```
df.countries.sort_values(by='nobel_wins_per_capita',\
    ascending=False).nobel_per_capita.plot(kind='bar',\
    figsize=(12, 4))
```

![dvpj 1108](assets/dvpj_1108.png)

###### Figure 10-8\. National prize numbers per capita

This shows the Caribbean Island of Saint Lucia taking top place. Home to the Nobel Prize–winning poet [Derek Walcott](https://en.wikipedia.org/wiki/Derek_Walcott), its small population of 175,000 gives it a high Nobel Prizes per capita.

Let’s see how things stack up with the larger countries by filtering the results for countries that have won more than two Nobel Prizes:

```
df_countries[df_countries.nobel_wins > 2]\
        .sort_values(by='nobel_wins_per_capita', ascending=False)\
        .nobel_wins_per_capita.plot(kind='bar')
```

The results in [Figure 10-9](#ch10.xhtml_explore_per_cap_filter) show the Scandinavian countries and Switzerland punching above their weight.

![dvpj 1109](assets/dvpj_1109.png)

###### Figure 10-9\. National prize numbers per capita, filtered for three or more wins

Changing the metric for national prize counts from absolute to per capita makes a big difference. Let’s now refine our search a little and focus on the prize categories, looking for interesting nuggets there.

## Prizes by Category

Let’s drill down a bit into the absolute prize data and look at wins by category. This will require grouping by country and category columns, getting the size of those groups, unstacking the resulting `Series` and then plotting the columns of the resulting `DataFrame`. First we get our categories with country group sizes:

```
nat_cat_sz = df.groupby(['country', 'category']).size()
.unstack()
nat_cat_sz
Out:
category     Chemistry  Economics  Literature  Peace  \...
country
Argentina            1        NaN         NaN      2
Australia          NaN          1           1    NaN
Austria              3          1           1      2
Azerbaijan         NaN        NaN         NaN    NaN
Bangladesh         NaN        NaN         NaN      1
```

We then use the `nat_cat_sz` `DataFrame` to produce subplots for the six Nobel Prize categories:

```
COL_NUM = 2
ROW_NUM = 3

fig, axes = plt.subplots(ROW_NUM, COL_NUM, figsize=(12,12))

for i, (label, col) in enumerate(nat_cat_sz.iteritems()): 
    ax = axes[int(i/COL_NUM), i%COL_NUM]
    col = col.order(ascending=False)[:10] 
    col.plot(kind='barh', ax=ax)
    ax.set_title(label)

plt.tight_layout() 
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO8-1)

`iteritems` returns an iterator for the `DataFrames` columns in form of (column_label, column) tuples.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO8-2)

`order` orders the column’s `Series` by first making a copy. It is the equivalent of `sort(inplace=False)`.

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO8-3)

`tight_layout` should prevent label overlaps among the subplots. If you have any problems with `tight_layout`, see the end of [“Titles and Axes Labels”](#ch09.xhtml_sect_mpl_titles).

This produces the plots in [Figure 10-10](#ch10.xhtml_explore_nat_cat).

A couple of interesting nuggets from [Figure 10-10](#ch10.xhtml_explore_nat_cat) are the United States’ overwhelming dominance of the Economics prize, reflecting a post-WWII economic consensus, and France’s leadership of the Literature prize.

![dvpj 1110](assets/dvpj_1110.png)

###### Figure 10-10\. Prizes by country and category

## Historical Trends in Prize Distribution

Now that we know the aggregate prize stats by country, are there any interesting historical trends to the prize distribution? Let’s explore this with some line plots.

First, let’s increase the default font size to 20 points to make the plot labels more legible:

```
plt.rcParams['font.size'] = 20
```

We’re going to be looking at prize distribution by year and country, so we’ll need a new unstacked `DataFrame` based on these two columns. As previously, we add a `new_index` to give continuous years:

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

The trend we’re interested in is the cumulative sum of Nobel Prizes by country over its history. We can further explore trends in individual categories, but for now we’ll look at the total for all. Pandas has a handy `cumsum` method for just this. Let’s take the United States column and plot it:

```
by_year_nat_sz['United States'].cumsum().plot()
```

This produces the chart in [Figure 10-11](#ch10.xhtml_explore_cumsum_us).

![dvpj 1111](assets/dvpj_1111.png)

###### Figure 10-11\. Cumulative sum of US prize winners over time

The gaps in the line plot are where the fields are `NaN`, years when the US won no prizes. The `cumsum` algorithm returns `NaN` here. Let’s fill those in with a zero to remove the gaps:

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

This produces the cleaner chart shown in [Figure 10-12](#ch10.xhtml_explore_cumsum_us_gapless).

![dvpj 1112](assets/dvpj_1112.png)

###### Figure 10-12\. Cumulative sum of US prize winners over time

Let’s compare the US prize rate with that of the rest of the world:

```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() 
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) 
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO9-1)

Gets the list of country column names and removes United States.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO9-2)

Uses our list of non-US country names to create a `'Not_US'` column, the sum of all the prizes for countries in the `not_US` list.

This code produces the chart shown in [Figure 10-13](#ch10.xhtml_explore_cumsum_us_notus).

![dvpj 1113](assets/dvpj_1113.png)

###### Figure 10-13\. United States versus rest of world prize hauls

Where the `'Not_US'` haul shows a steady increase over the years of the prize, the US shows a rapid increase around the end of World War II. Let’s investigate that further, looking at regional differences. We’ll focus on the two or three largest winners for North America, Europe, and Asia:

```
by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

regions = [ 
    {'label':'N. America',
      'countries':['United States', 'Canada']},
    {'label':'Europe',
     'countries':['United Kingdom', 'Germany', 'France']},
    {'label':'Asia',
     'countries':['Japan', 'Russia', 'India']}
]

for region in regions: 
    by_year_nat_sz[region['label']] =\
        by_year_nat_sz[region['countries']].sum(axis=1)

by_year_nat_sz[[r['label'] for r in regions]].cumsum()\
  .plot() 
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO10-1)

Our continental country list created by selecting the biggest two or three winners in the three continents compared.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO10-2)

Creates a new column with a region label for each `dict` in the `regions` list, summing its `countries` members.

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO10-3)

Plots the cumulative sum of all the new region columns.

This gives us the plot in [Figure 10-14](#ch10.xhtml_explore_cumsum_regions). The rate of Asia’s prize haul has increased slightly over the years, but the main point of note is North America’s huge increase in prizes around the mid-1940s, overtaking a declining Europe in total prizes around the mid-1980s.

![dvpj 1114](assets/dvpj_1114.png)

###### Figure 10-14\. Historical prize trends by region

Let’s improve the resolution of the previous national plots by summarizing the prize rates for the 16 biggest winners, excluding the outlying United States:

```
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True)  

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\ 
    sharex=True, sharey=True, 
    figsize=(12,12))

for i, nat in enumerate(by_nat.index[1:17]): 
    ax = axes[i/COL_NUM, i%ROW_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax) 
    ax.set_title(nat)
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO11-1)

Sorts our country groups from highest to lowest win hauls.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO11-2)

Gets a 4×4 grid of axes with shared x- and y-axes for normalized comparison.

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO11-4)

Enumerates over the sorted index from second row (1), excluding the US (0).

[![4](assets/4.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO11-5)

Selects the `nat` country name column and plots its cumulative sum of prizes on the grid axis `ax`.

This produces [Figure 10-15](#ch10.xhtml_explore_nat_grid), which shows some nations like Japan, Australia, and Israel on the rise historically, while others flatten off.

![dvpj 1115](assets/dvpj_1115.png)

###### Figure 10-15\. Prize rates for the 16 largest national winners after the US

Another good way to summarize national prize rates over time is by using a heatmap and dividing the totals by decade. The Seaborn library provides a good heatmap. Let’s import it and use its `set` method to increase the font size of its labels by scaling them:

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

The division of data into chunks is also known as [*binning*](https://en.wikipedia.org/wiki/Data_binning), as it creates *bins* of data. Pandas has a handy `cut` method for just this job, taking a column of continuous values—in our case, Nobel Prize years—and returning ranges of a specified size. You can supply the `DataFrame`’s `groupby` method with the result of `cut` and it will group by the range of indexed values. The following code produces [Figure 10-16](#ch10.xhtml_explore_heatmap_nat_year).

```
bins = np.arange(df.year.min(), df.year.max(), 10) 

by_year_nat_binned = df.groupby('country',\
    [pd.cut(df.year, bins, precision=0)])\ 
    .size().unstack().fillna(0)

plt.figure(figsize=(8, 8))

sns.heatmap(\
  by_year_nat_binned[by_year_nat_binned.sum(axis=1) > 2],\ 
  cmap='rocket_r') 
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO12-1)

Gets our bin ranges for the decades from 1901 (1901, 1911, 1921…).

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO12-2)

Cuts our Nobel Prize years into decades using the `bins` ranges with `precision` set to `0`, to give integer years.

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO12-3)

Before heatmapping, we filter for those countries with over two Nobel Prizes.

[![4](assets/4.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO12-4)

We use the continuous *rocket_r* heatmap to highlight the differences. Check out all the Pandas color palettes [here](https://seaborn.pydata.org/tutorial/color_palettes.xhtml).

[Figure 10-16](#ch10.xhtml_explore_heatmap_nat_year) captures some interesting trends, such as Russia’s brief flourishing in the 1950s, which petered out around the 1980s.

Now that we’ve investigated the Nobel Prize nations, let’s turn our attention to the individual winners. Are there any interesting things we can discover about them using the data at hand?

![dvpj 1116](assets/dvpj_1116.png)

###### Figure 10-16\. Nations’ Nobel Prize hauls by decade

# Age and Life Expectancy of Winners

We have the date of birth for all our winners and the date of death for 559 of them. Combined with the year in which they won their prizes, we have a fair amount of individual data to mine. Let’s investigate the age distribution of winners and try to glean some idea of the winners’ longevity.

## Age at Time of Award

In [Chapter 8](#ch08.xhtml_chapter_cleaning) we added an `'award_age'` column to our Nobel Prize dataset by subtracting the winners’ ages from their prize years. A quick and easy win is to use Pandas’ histogram plot to assess this distribution:

```
df['award_age'].hist(bins=20)
```

Here we require that the age data be divided into 20 bins. This produces [Figure 10-17](#ch10.xhtml_explore_hist_award_age), showing that the early 60s is a sweet spot for the prize and if you haven’t achieved it by 100, it probably isn’t going to happen. Note the outlier around 20, which is the recently awarded 17-year-old recipient of the Peace Prize, [Malala Yousafzai](https://en.wikipedia.org/wiki/Malala_Yousafzai).

![dvpj 1117](assets/dvpj_1117.png)

###### Figure 10-17\. Distribution of ages at time of award

We can use Seaborn’s `displot` to get a better feel for the distribution, adding a kernel density estimate (KDE)^([2](#ch10.xhtml_idm45252283130752)) to the histogram. The following one-liner produces [Figure 10-18](#ch10.xhtml_explore_hist_award_age_kde), showing that our sweet spot is around 60 years of age:

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![dvpj 1118](assets/dvpj_1118.png)

###### Figure 10-18\. Distribution of ages at time of award with KDE superimposed

A [box plot](https://en.wikipedia.org/wiki/Box_plot) is a good way of visualizing continuous data, showing the quartiles, the first and third marking the edges of the box and the second quartile (or median average) marking the line in the box. Generally, as in [Figure 10-19](#ch10.xhtml_explore_boxplot_age_gen), the horizontal end lines (known as the whisker ends) indicate the max and min of the data. Let’s use a Seaborn box plot and divide the prizes by gender:

```
sns.boxplot(df, x='gender', y='award_age')
```

This produces [Figure 10-19](#ch10.xhtml_explore_boxplot_age_gen), which shows that the distributions by gender are similar, with women having a slightly lower average age. Note that with far fewer female prize winners, their statistics are subject to a good deal more uncertainty.

![dvpj 1119](assets/dvpj_1119.png)

###### Figure 10-19\. Ages of prize winners by gender

Seaborn’s rather nice violinplot combines the conventional box plot with a kernel density estimation to give a more refined view of the breakdown by age and gender. The following code produces [Figure 10-20](#ch10.xhtml_explore_violin_age_gen).

```
sns.violinplot(data=df, x='gender', y='award_age')
```

![dvpj 1120](assets/dvpj_1120.png)

###### Figure 10-20\. Violinplots of prize-age distribution by gender

## Life Expectancy of Winners

Now let’s look at the longevity of Nobel Prize winners, by subtracting the available dates of death from their respective dates of birth. We’ll store this data in a new `'age_at_death'` column:

```
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                     .dt.days/365 
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO13-1)

`datetime64` data can be added and subtracted in a sensible fashion, producing a Pandas `timedelta` column. We can use its `dt` method to get the interval in days, dividing this by 365 to get the age at death as a float.

We make a copy of the `'age_at_death'` column,^([3](#ch10.xhtml_idm45252282955248)) removing all empty `NaN` rows. This can then be used to make the histogram and KDE shown in [Figure 10-21](#ch10.xhtml_explore_hist_aad).

```
age_at_death = df[df.age_at_death.notnull()].age_at_death 

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO14-1)

Removes all `NaN`s to clean the data and reduce plotting errors (e.g., `distplot` fails with `NaN`s).

![dvpj 1121](assets/dvpj_1121.png)

###### Figure 10-21\. Life expectancy of the Nobel Prize winners

[Figure 10-21](#ch10.xhtml_explore_hist_aad) shows the Nobel Prize winners to be a remarkably long-lived bunch, with an average age in the early 80s. This is all the more impressive given that the large majority of winners are men, who have considerably lower average life expectancies in the general population than women. One contributary factor to this longevity is the selection bias we saw earlier. Nobel Prize winners aren’t generally honored until they’re in their late 50s and 60s, which removes the subpopulation who died before having the chance to be acknowledged, pushing up the longevity figures.

[Figure 10-21](#ch10.xhtml_explore_hist_aad) shows some centenarians among the prize winners. Let’s find them:

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                     name                category  year
101          Ronald Coase               Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine 1986
```

Now let’s superimpose a couple of KDEs to show differences in mortality for male and female recipients:

```
df_temp = df_temp[df.age_at_death.notnull()] 
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO15-1)

Creates a `DataFrame` with only valid `'age_at_death'` fields.

This produces [Figure 10-22](#ch10.xhtml_explore_aad_kde), which, allowing for the small number of female winners and flatter distribution, shows the male and female averages to be close. Female Nobel Prize winners seem to live relatively shorter lives than their counterparts in the general population.

![dvpj 1122](assets/dvpj_1122.png)

###### Figure 10-22\. Nobel Prize winner life expectancies by gender

A violinplot provides another perspective, shown in [Figure 10-23](#ch10.xhtml_explore_aad_violin).

```
sns.violinplot(data=df, x='gender', y='age_at_death',\
               aspect=2, height=4)
```

![dvpj 1123](assets/dvpj_1123.png)

###### Figure 10-23\. Winner life expectancies by gender

## Increasing Life Expectancies over Time

Let’s do a little historical demographic analysis by seeing if there’s a correlation between the date of birth of our Nobel Prize winners and their life expectancy. We’ll use one of Seaborn’s `lmplot`s to provide a scatter plot and line-fitting with confidence intervals (see [“Seaborn”](#ch09.xhtml_mpl_seaborn)).

```
df_temp = df[df.age_at_death.notnull()] 
data = pd.DataFrame( 
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
  height=6, aspect=1.5)
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO16-1)

Creates a temporary `DataFrame`, removing all the rows with no `'age_at_death'` field.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO16-2)

Creates a new `DataFrame` with only the two columns of interest from the refined `df_temp`. We grab only the year from the `date_of_birth`, using its [`dt` accessor](http://pandas.pydata.org/pandas-docs/stable/basics.xhtml#basics-dt-accessors).

This produces [Figure 10-24](#ch10.xhtml_explore_birth_death), showing an increase in life expectancy of a decade or so over the prize’s duration.

![dvpj 1124](assets/dvpj_1124.png)

###### Figure 10-24\. Correlating date of birth with age at death

# The Nobel Diaspora

While cleaning our Nobel Prize dataset in [Chapter 8](#ch08.xhtml_chapter_cleaning), we found duplicate entries recording the winner’s place of birth and country at time of winning. We preserved these, giving us 104 winners whose country at time of winning was different from their country of birth. Is there a story to tell here?

A good way to visualize the movement patterns from the winners’ country of birth to their adopted country is by using a heatmap to show all `born_in`/`country` pairs. The following code produces the heatmap in [Figure 10-25](#ch10.xhtml_explore_diaspora):

```
by_bornin_nat = df[df.born_in.notnull()].groupby(\ 
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in' 
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",\ 
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

[![1](assets/1.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO17-1)

Selects all rows with a `'born_in'` field, and forms groups on this and the country column.

[![2](assets/2.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO17-2)

We rename the row index and column names to make them more descriptive.

[![3](assets/3.png)](#ch10.xhtml_co_exploring_data_with_pandas_CO17-3)

Seaborn’s `heatmap` attempts to set the correct bounds for the data, but in this case, we must manually adjust the limits (`vmin` and `vmax`) to see all the cells.

[Figure 10-25](#ch10.xhtml_explore_diaspora) shows some interesting patterns, which tell a tale of persecution and sanctuary. First, the United States is the overwhelming recipient of relocated Nobel winners, followed by the United Kingdom. Note that the biggest contingents for both (except cross-border traffic from Canada) are from Germany. Italy, Hungary, and Austria are the next largest groups. Examining the individuals in these groups shows that the majority were displaced as a result of the rise of antisemitic fascist regimes in the run-up to World War II and the increasing persecution of Jewish minorities.

![dvpj 1125](assets/dvpj_1125.png)

###### Figure 10-25\. The Nobel Prize diaspora

To take an example, all four of the Nobel winners who moved from Germany to the United Kingdom were German research scientists with Jewish ancestry who moved in response to the Nazis’ rise to power:

```
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]

Out:
                    name date_of_birth                category
119  Ernst Boris Chain    1906-06-19  Physiology or Medicine
484   Hans Adolf Krebs    1900-08-25  Physiology or Medicine
486           Max Born    1882-12-11                 Physics
503       Bernard Katz    1911-03-26  Physiology or Medicine
```

Ernst Chain pioneered the industrial production of penicillin. Hans Krebs discovered the Krebs cycle, one of the most important discoveries in biochemistry, which regulates the energy production of cells. Max Born was one of the pioneers of quantum mechanics, and Bernard Katz uncovered the fundamental properties of synaptic junctions in neurons.

There are many such illustrious names among the winning emigrants. One interesting discovery is the number of prize winners who were part of the famous [Kindertransport](https://en.wikipedia.org/wiki/Kindertransport), an organized rescue effort that took place nine months before the outbreak of WWII and saw 10,000 Jewish children from Germany, Austria, Czechoslovakia, and Poland transported to the United Kingdom. Of these children, four went on to win a Nobel Prize.

# Summary

In this chapter, we explored our Nobel Prize dataset, probing the key fields of gender, category, country, and year (of prize) looking for interesting trends and stories we can tell or enable visually. We used a fair number of Matplotlib (by way of Pandas) and Seaborn’s plots, from basic bar charts to more complicated statistical summaries like violinplots and heatmaps. Mastery of these tools and the others in the Python chart armory will allow you to quickly get the feel of your datasets, which is a prerequisite to building a visualization around them. We found more than enough stories in the data to suggest a web visualization. In the next chapter we will imagine and design just such a Nobel Prize winner visualization, cherry-picking the nuggets gained in this chapter.

^([1](#ch10.xhtml_idm45252285418560-marker)) Anecdotally, no one I have asked in person or in talk audiences has known the name of the *other* female Nobel Prize winner for Physics.

^([2](#ch10.xhtml_idm45252283130752-marker)) See [Wikipedia](https://en.wikipedia.org/wiki/Kernel_density_estimation) for details. Essentially the data is smoothed and a probability density function derived.

^([3](#ch10.xhtml_idm45252282955248-marker)) We are ignoring leap years and other subtle, complicating factors in deriving years from days.

# About the Author

**Kyran Dale** is a jobbing programmer, ex-research scientist, recreational hacker, independent researcher, occasional entrepreneur, cross-country runner and improving jazz pianist. During 15 odd years as a research scientist he hacked a lot of code, learned a lot of libraries and settled on some favorite tools. These days he finds Python, JavaScript, and a little C++ goes a long way to solving most problems out there. He specializes in fast-prototyping and feasibility studies, with an algorithmic bent but is happy to just build cool things.