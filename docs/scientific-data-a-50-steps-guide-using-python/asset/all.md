![](mark_cov_9783111334578.png)

![epub-cover-image](mark_cov_9783111334578.png)

De Gruyter Textbook

ISBN 9783111334578

e-ISBN (PDF) 9783111334608

e-ISBN (EPUB) 9783111334707

Bibliographic information published by the Deutsche Nationalbibliothek

The Deutsche Nationalbibliothek lists this publication in the Deutsche Nationalbibliografie; detailed bibliographic data are available on the Internet at [http://dnb.dnb.de](http://dnb.dnb.de).

© 2024 Walter de Gruyter GmbH, Berlin/Boston

# Übersicht

1.  [Table of Contents](#toc.xhtml)

In eternal memory of my mother, **Anita** Hofmann,

who taught me the beauty of kindness by example. This book is a tribute to your generous spirit and the profound impact you had on all of us. May your legacy of love and compassion be an inspiration to many.

# Acknowledgements

Writing this book would not have been possible without the help and support of people I had the pleasure to work with in both academia and the chemical industry.

I would also like to express my gratitude to the team at De Gruyter for allowing me to write this book as an extension to *Data Management for Natural Scientists – A Practical Guide to Data Extraction and Storage Using Python* with the intention of serving R&D scientists improve their data handling, analysis and visualization capabilities. More than ever before, I am convinced that these skills need to be considered holistically, and are essential to the skill set of any modern era practitioner in the scientific field.

Finally and endlessly, my gratitude goes to Katharina.

## Mission

The book is intended to serve as a “hands-on” guide to lower-level data processing routines for data generated in the context of natural sciences such as chemistry or materials science.

Referring to the Data – Information – Knowledge – Wisdom (DIKW) pyramid, the target here is to provide recipes for systematically ascending the steps of this model to speed up and improve the quality of your research. Everything shown here merely serves as a tool to support frequently encountered challenges in scientific workflows. Therefore, the focus is on the high-level programming language Python for all the concepts described here.

![](graphic/converted/b_9783111334608_fig_001.jpg)

The hypothetical scenario of this book is setting up a research project from scratch. In addition to the physical preparations needed, the following concepts recommend steps to additionally set up your project for success from a data management, analysis and visualization point of view. The process is illustrated with the help of a simplified real-world example.

*Scientific Data: A 50 Steps Guide using Python* provides a compilation of the data processing steps that are essential for natural scientists. It aims to point out the dualism of classical natural sciences as taught in universities and the ever-growing need for technological/digital capabilities. The book covers a representative use case where both technical issues and scientific aspects are equally considered. After the initialization of a sustainable Python environment, the discussion shifts from these technical aspects to more scientific issues such as the extraction of meaningful characteristics and multi-objective optimization. The concise problem-solution-discussion structure throughout the chapters, supported by Python code snippets, emphasizes the book’s ambition to serve as a practitioner’s guide. It will give you a solid understanding of how to analyze experimental data in a common natural scientific context and how to ensure the sustainable use of your findings.

## Audience

The book is addressed to graduate students of the natural sciences willing to improve their data handling skills and capabilities for long term accessibility of their experimental results. Another potential audience for the book are university professors who want to ensure a sustainable long-term use of experimentally collected data over several “generations” of students. An additional possible target audience could be small or medium-sized companies in the described field that are unable or unwilling to employ a full-time developer to handle advanced database environments and scientific staff with a strong background in data management. In this sense, the goal of the book is to promote a mutual understanding of the needs of both scientists and data engineers.

The greatest value of this book is probably inherent for (self-considered) *science dataists*. Although I could not find a strict definition of this term,[¹](#footnotes.xhtml_fn_1) it refers to my understanding of a (trained) R&D scientist using *data science* tools as an “add-on” to improve the speed and quality of his or her natural scientific work.

## Assumptions

This book does not require in-depth previous knowledge of Python or data management. Some experience with scripting languages is certainly helpful but not mandatory for understanding the key ideas of this book and along with the code snippets provided.

The examples presented here were created using Python 3 on a Windows machine.

## This book is not …

This book is not intended as a full-stack reference for all of the *packages* and functions used for the purpose of organizing the data related to the exemplary scientific question. Hence, there will be no detailed explanations of *arguments* and *keyword arguments*, i. e., the arguments passed to a Python function. This is particularly the case for those arguments, which are not used in the context of the examples presented. At this point, reference is made to the extensive and up-to-date online documentation of the relevant packages. For these sites, the documentation appropriate for your installed version is readily available.[²](#footnotes.xhtml_fn_2)^,[³](#footnotes.xhtml_fn_3)^,[⁴](#footnotes.xhtml_fn_4) Furthermore, this book does not claim to show programming excellence in every line of code or syntactic perfection. Rather, it condenses the experience I have gained over the last few years working with Python in a natural scientific context on a daily basis. In short: This is a book by a so-called *practitioner* for aspiring practitioners.

## Contents of this book

### Basics

Summarizes the first steps in setting up your R&D project for success. In particular, it covers recommendations for getting Python up and running, managing Python packages via virtual environments, configuring the spyder integrated development environment (IDE) and the benefits of creating a GitHub account and repositories are covered therein. It also covers synchronization via *Github Desktop* and the basics of *Markdown*.

### Organization

Before we begin the deep dive, we will first review the overall concept sketch that we need to keep in mind throughout the process in order to not lose sight of our target. Next, we will demonstrate initializing a project via the poetry package and tracking the environment created. In addition, poetry is also helpful for sharing projects once they are complete (or in an intermediate state). The remaining concepts in this section cover path handling on local drives, the benefits of writing convenience functions, the use of *toml* files and introduce the concept of *testing*.

### Interfacing with common data formats

Handling experimental results or other source files is an integral part of hands-on scientific R&D work. Accordingly, reading the contents of Microsoft^® Excel^®, *txt*-, *Microsoft*^(*®*) *Word*^(*®*)- and *pdf*-files. Retrieving information from websites is also briefly covered. The section concludes with a short excursion to *regular expressions* and reading/writing to a SQLite database.

### Planning experiments and/or building on legacy data/information

This is where the blank sheet approach meets the reality of legacy data. This section presents both concepts for proposing meaningful experiments from scratch and for leveraging already existing experimental results and conditions.

### Collecting experimental data / lab work phase

Here we describe approaches for collecting experimental data in an efficient way during the lab work phase. In the case of the first approach of using dedicated Python packages that are already available, we move on to towards the building the missing parts[⁵](#footnotes.xhtml_fn_5) (in our opinion).

### Visualization of experimental results

For the visualization of experimental results, plotting using the packages matplotlib, seaborn and plotly is demonstrated. Additionally, some concepts for visualizing multidimensional datasets are presented.

### Approaching the scientific questions (modeling and recommendation)

This section covers the heart of the R&D process, which benefits most from a combination of in-depth scientific knowledge and advanced data processing and analysis skills. This is where the previously mentioned *science dataists* tend to shine.

A scientific background is certainly helpful for selecting *relevant* data and information. However, modeling the relations between defined inputs and obtained outputs is more in the realm of data science. With the models as – ideally – *digital twins* available through different tools, R&D scientists can simulate and thereby validate system behavior. This clearly shows the close connection between *natural sciences* and *data science* at the very core of the *data scientific* process.

Additionally, a method is proposed for dealing with too few experiments.[⁶](#footnotes.xhtml_fn_6) The section concludes with the idea of numerically solving the “reverse design problem” applying multi-objective optimization and an introduction to formalized causal inference.

### Sharing the project

Ideally, sharing the results of your work concludes a hopefully successful project. Once again, the poetry package is shown to be an effective tool for building files for distribution and publishing the package to package indices such as The Python Package Index (PyPI). Additionally, the option of sharing contents via streamlit applications is demonstrated.

### Further reading

This concluding section addresses additional topics such as ensuring *code styling* using the black package, configuring pre-commit and a primer on building standalone solutions using the PyQt package.

## Conventions used in this book

The following typographical conventions are used in this book:

*Italic*

for new terms, URLs, file names, file extensions, path names and directories.

Typewriter

for commands, options, variables, attributes, keys, functions, types, classes, methods and modules.

Small caps

for Structured Query Language (SQL) keywords and queries.

This environment indicates additional information.

This environment indicates that attention should be paid to the issue described.

This environment indicates the option for some exercise based on the mentioned code snippet.

## Concerning code snippets

The attribution of code snippets considered useful for your project is appreciated but not necessarily required. An attribution regularly includes the title, author, publisher and ISBN. For the present case, this could be “*Scientific Data: A 50 Steps Guide using Python* by Matthias Hofmann, 2024, De Gruyter, ISBN-978-3-11-133457-8”.

The exemplary experimental results files and Python scripts shown in the following are available free of charge on

*   [https://www.degruyter.com/document/isbn/9783111334608/html](https://www.degruyter.com/document/isbn/9783111334608/html), and

*   [https://github.com/mj-hofmann/Concepts-Use-Case](https://github.com/mj-hofmann/Concepts-Use-Case).

## Microsoft^® copyrighted content

The references to and screenshots of Microsoft products herein comply with the conditions of Use of Microsoft copyrighted content ([https://www.microsoft.com/en-us/legal/intellectualproperty/copyright/permissions](https://www.microsoft.com/en-us/legal/intellectualproperty/copyright/permissions)). Accordingly, they are used with permission from Microsoft.

# Introduction and challenge

In the contemporary scientific landscape, the importance and impact of data science across disciplines cannot be overstated. This trend is particularly relevant in fields such as chemistry and materials science, where the generation and analysis of experimental data is fundamental to research endeavors. However, despite the increasing availability of data and the potential insights it holds, the education of natural scientists in these fields often falls short of equipping them with the necessary data (science) skills.

Traditionally, the emphasis in the education of chemists and material scientists has been on theoretical knowledge and experimental techniques. While proficiency in conducting experiments is undoubtedly essential, the ability to effectively analyze and derive meaningful insights from the resulting data is equally crucial. Unfortunately, many scientists in these fields lack the training and expertise necessary to harness the full potential of modern data analysis techniques.

By integrating data skills into the training of natural scientists, we can unlock numerous benefits for research quality and innovation. For instance, data science techniques such as machine learning algorithms have demonstrated immense potential in creating new materials with desired properties or optimizing chemical processes. These advancements not only accelerate the pace of discovery but also enable researchers to tackle increasingly complex challenges in their respective fields.

Moreover, proficiency in data analysis empowers scientists to extract valuable insights from large datasets, identifying patterns, trends and correlations that may not be apparent using traditional methods. This enhanced analytical capability not only strengthens the rigor and validity of scientific findings but also promotes reproducibility and transparency in research practices – both in academic and industrial research environments.

Bridging the gap between traditional scientific training and the demands of modern data-driven research requires a concerted effort in education and professional development. Incorporating routines focused on data analysis techniques and best practices for managing and analyzing scientific data into existing chemistry and materials science programs is essential.

Ultimately, equipping natural scientists with robust data science skills can greatly enhance the quality, impact, and relevance of their research efforts. Moreover, fostering interdisciplinary collaboration between chemists/materials scientists and data scientists will further catalyze innovation and drive progress in addressing pressing scientific challenges. Embracing data science as an integral part of scientific training is not only beneficial, but imperative to navigate the complexities of the modern scientific landscape.

# Basics

The concepts introduced in the next pages will serve as the basis for the considerations that follow. Please, keep in mind that a highly *personally opinionated* approach is used here.

It aims to cover topics that will assists in keeping your code base easier to maintain and share in the long run. A schematic representation of *why* you should opt for the approach presented here, which includes the use of a dedicated version control system, is given in [Figure 1](#chapter-002.xhtml_b_9783111334608-002_fig_001).

![](graphic/converted/b_9783111334608-002_fig_001.jpg)

Figure 1 Evolution of required effort and time for maintaining projects of increasing complexity with and without version control setup compared.

By skipping the initial effort of setting up version control and a dedicated environment, you can get started faster, but you can also reach the limits (in terms of time required) at considerably lower levels of complexity.

# 1 Getting hands on Python

## Problem

You want to install Python and regularly use packages on your machine.

## Context

If you are starting from scratch on your machine, you will need an installation of Python and some additional packages for, e. g., visualization and analysis that do not come with Python alone. *Anaconda* has proven to be a reliable so called *distribution* for simplified package management and deployment.

## Solution

Download the installer (for Windows or Mac) from [https://www.anaconda.com/](https://www.anaconda.com/) and follow the instructions of the installation wizard.

To verify the installation status, open the *Anaconda Prompt* and enter the commands conda –version and python –version to get the installed versions as indicated in [Figure 1.1](#9783111334578_001716.xhtml_b_9783111334608-003_fig_001).

![](graphic/converted/b_9783111334608-003_fig_001.jpg)

Figure 1.1 Verifying the installations of Anaconda and Python via the Anaconda Prompt.

## Discussion

In addition to providing the distribution, Anaconda is also a valuable resource for further information through newsletters and the periodic *State of Data Science report*,[¹](#footnotes.xhtml_fn_7) which highlights trends in the industry.

## Further reading

If you are having trouble with verifying your installation, consult the Anaconda troubleshooting guide ([https://docs.anaconda.com/reference/troubleshooting/](https://docs.anaconda.com/reference/troubleshooting/)) for possible sources of error. Also, running the Anaconda Prompt as an admin (if you have such privileges) may help in some cases.

# 2 Using virtual environments

## Problem

You want to ensure a specific combination/selection of packages in specific versions that will run with a specific version of your Python installation.

## Context

Typically, there is no need to build each and every part of, e. g., a data processing pipeline from scratch. In fact, as will be shown in a later concept, we explicitly want to use as much as possible (and as much as is considered useful) of what is already available, and adapt it to our needs.

This, however comes with the drawback that we are dependent on the defined version of the packages used in our code. This is where *Virtual Environments* come in. By relying on these environments, a defined combination of Python and package versions can be bound together and compiled for distribution.

## Solution

Open the *Anaconda Navigator* coming with the installation of Anaconda, navigate to the *Environments* in the left menu and click the *Create* button as shown in [Figure 2.1](#9783111334578_001831.xhtml_b_9783111334608-004_fig_001).

![](graphic/converted/b_9783111334608-004_fig_001.jpg)

Figure 2.1 Creation of a the virtual environment py39 via Anaconda Navigator.

In this example, we create a virtual environment named py39 using Python version 3.9.16.

## Discussion

To verify the successful creation of the py39 environment, we again rely on the Anaconda Prompt. After starting this console, there will be a *(base)*-string left to the home path, indicating that we are currently using the base environment as installed with Anaconda (see Concept [1](#9783111334578_001716.xhtml_b_9783111334608-003)). Using the conda-commands summarized in [Table 2.1](#9783111334578_001831.xhtml_b_9783111334608-004_tab_001), we can switch between the different environments, check the corresponding Python-versions and list the installed packages including version information using the command

![](graphic/converted/b_9783111334608-004_fig_002.jpg)

A screenshot of the commands including the output is shown in [Figure 2.2](#9783111334578_001831.xhtml_b_9783111334608-004_fig_002).

Table 2.1Overview of frequently used commands for managing virtual environments using conda.

| Task | Command |
| --- | --- |
| verify conda install and check version | conda info |
| activate the environment ENVNAME (before trying to install packages in this environment installing) | conda activate ENVNAME |
| get back to base environment | conda deactivate |
| list installed packages | conda list |
| list all environments and locations | conda env list |
| export environment information (platform + package specific) | conda env export ENVNAME>ENV.yml |
| import the enviroment ENVNAME from a *.yml* file | conda env create -n ENVNAME –file ENV.yml |

![](graphic/converted/b_9783111334608-004_fig_003.jpg)

Figure 2.2 Switching from the Anaconda base environment with Python-version 3.9.13 to the previously created virtual environment py39 with Python-version 3.9.16\. An overview of the installed packages is accessible via the pip list command.

## Further reading

A cheat sheet listing a summary of conda commands is available online ([https://docs.conda.io/projects/conda/en/latest/_downloads/843d9e0198f2a193a3484886fa28163c/conda-cheatsheet.pdf](https://docs.conda.io/projects/conda/en/latest/_downloads/843d9e0198f2a193a3484886fa28163c/conda-cheatsheet.pdf)).

Additionally, the information for restoring the environment you just created can be saved to a *yml*-file to recreate it on another occasion or to share it with colleagues and/or other contributors using the command

![](graphic/converted/b_9783111334608-004_fig_004.jpg)

Note that exporting an environment as a yml file is also possible using the *Backup*-button in the *Environments* section of *Anaconda Navigator*. Following the commands in the cheat sheet referred to above, the appropriate environment can be recreated from the yml file.

# 3 Configuring your integrated development environment

## Problem

You want to use the previously (see Concept [2](#9783111334578_001831.xhtml_b_9783111334608-004)) created virtual environment for scripting and coding in your chosen IDE.[¹](#footnotes.xhtml_fn_8)

## Context

The virtual environment created so far only defines a set of tools available for certain scripting tasks. The “packaging” into environments allows the code to be run at a later time as newer versions of Python (and especially third-party packages) are released. Using virtual environments also ensures smooth collaboration between you and your colleagues working on different physical machines. The present section shows how the virtual environment concepts can be used within the IDE, i. e., the program where the coding takes place.

## Solution

Open the *Anaconda Prompt*, activate the environment we want our IDE to be aware of, and show its information summary. The commands and console output are shown in [Figure 3.1](#9783111334578_002111.xhtml_b_9783111334608-005_fig_001).

In particular, we are interested in the information provided in the line *active env location*. This is the path where the environment installation of Python and its installed packages “live” are located. Next, we want to share this information with our chosen IDE, *spyder*. Therefore, we open this application, navigate to *Tools* ⇒*Preferences* ⇒*Python interpreter*. In the text entry labeled “Use the following Python interpreter” we paste the just obtained *active env location* followed by *python.exe* according to [Figure 3.2](#9783111334578_002111.xhtml_b_9783111334608-005_fig_002).

After successfully specifying the environment, its name and the Python version is printed in the bottom line of the IDE. After a restart, an error message similar to the one shown in [Figure 3.3](#9783111334578_002111.xhtml_b_9783111334608-005_fig_003) may be displayed in the console window. To solve this issue, run the suggested command in the *Anaconda Prompt*, wait for the installation to complete, and restart spyder.

![](graphic/converted/b_9783111334608-005_fig_001.jpg)

Figure 3.1 Locating the active virtual environment for further use in the IDE via the commands conda activate concepts and conda info.

![](graphic/converted/b_9783111334608-005_fig_002.jpg)

Figure 3.2 Specifying the Python executable of the virtual environment concepts in the spyder IDE.

## Discussion

Switching between multiple virtual environments is also possible in other popular IDEs such as Visual Studio Code (VS Code)[²](#footnotes.xhtml_fn_9) or PyCharm[³](#footnotes.xhtml_fn_10).

![](graphic/converted/b_9783111334608-005_fig_003.jpg)

Figure 3.3 Missing spyder-kernels module error.

## Further reading

For more information on handling multiple virtual environments in VSCode and PyCharm, see the links below.

*   VS Code: [https://code.visualstudio.com/docs/python/environments](https://code.visualstudio.com/docs/python/environments)

*   PyCharm [https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html#python_create_virtual_env](https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html#python_create_virtual_env)

# 4 Having a GitHub account

## Problem

You want to work productively and securaly both on your own and also in teams with collaborators on a shared code base. Furthermore, you want to be able to track changes to your code over time, trace errors and restore specific statuses over time.

## Context

When writing new code, you typically “break things”. This is true for lines you write on your own, but even more so when you work collaboratively. In this scenario, the additional challenge is how a change introduced by a contributor might affect the changes you had in mind. To keep track of all these modifications and combine them into a unified working codebase, *GitHub* has you covered. Accordingly, Git is the single most popular version control system in use today.[¹](#footnotes.xhtml_fn_11)

## Solution

Navigate to [https://github.com/](https://github.com/), click the *Sign Up* button and follow the guided process. Upon completion, you will be able to log in to your homepage to get an overview of your recent activities as indicated in [Figure 4.1](#9783111334578_002292.xhtml_b_9783111334608-006_fig_001).

![](graphic/converted/b_9783111334608-006_fig_001.jpg)

Figure 4.1 Exemplary home screen of my GitHub account.

## Discussion

Please note, that having and using a GitHub account in the field of software development/coding is as common as other types of social media such as Twitter, LinkedIn, Facebook and the like.

It is both a way of sharing your work with the world and a great place to learn from successful projects. Just browse the code snippets to find out how certain aspects have been implemented in one of the projects you are working with.

In addition to GitHub, there is also GitLab, which can be considered a “private” version of GitHub, where only a selection of people can access the source code. Therefore, GitLab is typically used in the enterprise context. GitLab has some notable key advantages over GitHub, as it provides developers with an unlimited number of private repositories that can be used with a built-in continuous integration system.[²](#footnotes.xhtml_fn_12)

## Further reading

Working with Git can be a challenge in itself and is covered in great detail in numerous books. For getting a first impression and/or a refresher on Git, check out the links below.

*   GitHub quickstart: [https://docs.github.com/en/get-started/quickstart/hello-world](https://docs.github.com/en/get-started/quickstart/hello-world)

*   git cheat sheet: [https://education.github.com/git-cheat-sheet-education.pdf](https://education.github.com/git-cheat-sheet-education.pdf)

# 5 Creating repositories for dedicated projects

## Problem

You need some “space” to store your code, supporting information, context and smaller amounts of data.[¹](#footnotes.xhtml_fn_13)

## Context

Assuming you want to compile a bundle of Python scripts, the packages used, experimental data, insights and conclusions drawn in a traceable manner, using a repository on GitHub (see Concept [4](#9783111334578_002292.xhtml_b_9783111334608-006)) is the way to go. Furthermore, the repo can be specified as *private* or *public*. This defines who can see your repo. You should also create a repo with a README file to provide room for a more extensive description, add a *.gitignore* file based on the Python template, and select a license based on your needs.[²](#footnotes.xhtml_fn_14)

After confirming the creation of the repo, we will be redirected to the homepage of the repo as shown in [Figure 5.1](#9783111334578_002410.xhtml_b_9783111334608-007_fig_001).

## Solution

Navigate to the *Repositories* section of your GitHub profile and press the *New*-button. The page that appears allows you to define a repo[³](#footnotes.xhtml_fn_15) name and set a short description.

![](graphic/converted/b_9783111334608-007_fig_001.jpg)

Figure 5.1 Home screen of the newly created repo *Concepts-Use-Case*.

## Discussion

Note that the repo you just created already contains three files:

*   *.gitignore* This text tells the version control system which files or folders to ignore in a project. Typically, temporary “helper” files are excluded. Some developers also want to exclude generated images or pdf files. Since this depends heavily on the intended use, just be aware, that this file is the place to go to have files either tracked or not.

*   *LICENCE* Contains information about the license *chosen* for the project.

*   *README* Should contain a description of what is covered in the repo, how to get it running, possible issues, an outline, and anything else you think might be relevant for someone else trying to use it.

Interestingly, the short description defined earlier has already found its way into the rendered version of the README[⁴](#footnotes.xhtml_fn_16) below the list of files as shown in [Figure 5.1](#9783111334578_002410.xhtml_b_9783111334608-007_fig_001).

## Further reading

*   About large files on GitHub: [https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

*   Repository size limits for GitHub.com: [https://stackoverflow.com/questions/38768454/repository-size-limits-for-github-com](https://stackoverflow.com/questions/38768454/repository-size-limits-for-github-com).

*   Setting repository visibility: [https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility).

*   Selecting a licence: [https://choosealicense.com/](https://choosealicense.com/).

*   *.gitignore* How To: [https://github.com/kenmueller/gitignore](https://github.com/kenmueller/gitignore).

# 6 Synchronizing GitHub desktop

## Problem

You want to work on a code base and with the files stored in a repo (see Concept [5](#9783111334578_002410.xhtml_b_9783111334608-007)) locally on your computer, using the version control capabilities of GitHub.

## Context

Following the previous steps, we have a dedicated “space” or repo where we can store code and files *online*. In order to mirror this repo on our machine (and also to allow for collaboration with others), we want to synchronize it. The application *GitHub Desktop* is highly recommended for this purpose.

## Solution

First, go to [https://desktop.github.com/](https://desktop.github.com/) to download *GitHub Desktop* and install the application by following the steps provided by the installation wizard.

Navigate to the home screen of the repository you want to work with, e. g., [https://github.com/mj-hofmann/Concepts-Use-Case](https://github.com/mj-hofmann/Concepts-Use-Case), press the green *Code* button and click on the text *Open with GitHub Desktop*.

To complete the synchronization, confirm by specifying where you want to have the files *locally* and press the *Clone* button as shown in [Figure 6.1](#9783111334578_002604.xhtml_b_9783111334608-008_fig_001).

![](graphic/converted/b_9783111334608-008_fig_001.jpg)

Figure 6.1 Cloning a repo to a specified local path using the “Open with GitHub Desktop” function. The action has to be confirmed by pressing the *Clone* button.

Upon successful completion, the three files mentioned in the previous concept (see Concept [5](#9783111334578_002410.xhtml_b_9783111334608-007)) are now available on your machine for further modification, tracking of changes, and mirroring back to the online repository (see [Figure 6.2](#9783111334578_002604.xhtml_b_9783111334608-008_fig_002)).

![](graphic/converted/b_9783111334608-008_fig_002.jpg)

Figure 6.2 Changes in the *README.md* file are indicated in the *Changes* tab on the left hand side of the interface. The commit message “Update README” is specified for human-readable tracking of the changes. To make the changes effective on the *remote*, click the *Commit to main* and then the “Push origin” buttons.

## Discussion

You may be wondering why it is important to have the same files both online and on your machine. The key idea in the scenario described here is to use the online version on *GitHub*, the so-called *remote* or *origin*, as the latest “approved” version of your code and/or project status.

Changes to your local codebase are tracked after you save the files, but are only available online after you perform the commit and push-actions. *GitHub Desktop* will take care of this for you, but of course you can also use the command line to perform these steps.[¹](#footnotes.xhtml_fn_17)

Working in teams makes this approach even more interesting. Generally, developing new features, analyzing certain aspects of a dataset and compiling summaries is done locally. Once you are satisfied with the result, you mirror it to the online version. This “back and forth” between your local copy and the remote one is *the* decisive pattern of version control systems.

Accordingly, the README file has been changed to illustrate the process of making local changes available on the *remote*.

## Further reading

*   git – the simple guide: [https://rogerdudler.github.io/git-guide/](https://rogerdudler.github.io/git-guide/).

*   git: [https://git-scm.com/](https://git-scm.com/).

*   git workflows: [https://www.atlassian.com/git/tutorials/comparing-workflows](https://www.atlassian.com/git/tutorials/comparing-workflows).

*   git cheat sheet: [https://education.github.com/git-cheat-sheet-education.pdf](https://education.github.com/git-cheat-sheet-education.pdf).

*   git cheat sheet (GitLab): [https://about.gitlab.com/images/press/git-cheat-sheet.pdf](https://about.gitlab.com/images/press/git-cheat-sheet.pdf).

# 7 Knowing basic markdown

## Problem

You want to have a properly formatted *README*-file (see Concept [5](#9783111334578_002410.xhtml_b_9783111334608-007)) on the front page of your repo, including sections, lists, formatted code snippets, and images.

## Context

*Markdown* is a lightweight markup language for creating formatted text using a text editor. It is widely used in blogging, instant messaging, online forums, collaborative software, documentation pages, and readme files.[¹](#footnotes.xhtml_fn_18)

## Solution

Use Markdown in your *README*-file to introduce the formatting according to [Table 7.1](#9783111334578_002829.xhtml_b_9783111334608-009_tab_001).

Table 7.1Overview of the most common Markdown commands.

| Task | Command |
| --- | --- |
| Make a header | # Header |
| Make a sub-header | ## Subheader |
| New paragraph | Add a blank line |
| Make a linebreak | Add two spaces at end of line |
| Add horizontal lines | — |
| Bold text | ∗text∗ |
| Italic text | _text_ |
| Monospace text | ‘text‘ |
| Bullet points | - item 1 |
| Add a link | [link](http://example.com) |
| Add an image | ![Image](http://link-to-image.png) |

## Discussion

If writing Markdown is not your daily business, using an interactive editor (see list below) can be helpful both in terms of speed and achieving desired output.

Concerning the adaption of *README* files within a repo, note that they can also be edited online with the benefit of a preview tab, as shown in [Figure 7.1](#9783111334578_002829.xhtml_b_9783111334608-009_fig_001). In order to make these changes available to your local copy of the repo, click the “Pull origin” button in *GitHub Desktop*. The check for differences between the status on your machine and the *origin* is automatically run when GitHub Desktop starts.

![](graphic/converted/b_9783111334608-009_fig_001.jpg)

Figure 7.1 Editing a the *README* file in the online editor of *GitHub*.

## Further reading

The following list summarizes some helpful online tools for editing README files using Markdown.

*   StackEdit: [https://stackedit.io/](https://stackedit.io/)

*   Make a README: [https://www.makeareadme.com/](https://www.makeareadme.com/)

*   Readme generator: [https://readme.so/](https://readme.so/)

# Organization

So far, the concepts covered have focused on how to set up a Python environment for sustainable use by yourself, your colleagues, and anyone else you want to contribute.

Now, let’s switch gears and introduce the natural science use case we’ll be covering throughout the remainder of the book, broken down into smaller parts using the *concept* format. The goal of these *concept*s is to be sufficiently specific to highlight the challenges involved, but general or abstract enough to allow transfer to *your* scientific problem.

## What is the scientific challenge?

In the following, we will consider the hypothetical case of a an adhesive formulation[¹](#footnotes.xhtml_fn_19) consisting of three components A, B and C. The essential challenge of formulation is to balance out multiple factors in a possibly “ideal” way, i. e., to find an acceptable compromise of properties. In many cases, product quality – however quantified – is opposed to the formulation cost.

In our example, we want to find an *optimal* combination of the components A, B and C to yield a product with the following properties, as sketched in [Figure 2](#9783111334578_003104.xhtml_b_9783111334608-010_fig_001):

![](graphic/converted/b_9783111334608-010_fig_001.jpg)

Figure 2 Conceptual relation between a formulation’s composition and its resulting properties as accessible via experimental characterization application, and/or calculation.

*   decent workability,

*   strong adhesive power,

*   short curing times and

*   low cost.

Also, it is important to note that the primary task of a scientist is not to find “the optimum” as and end in itself. Rather, the task is to develop a systematic or mechanistic understanding of the relationships between the factors you can change (here, fractions of the components A, B and C) and the resulting changes in the observed, i. e., measured characteristics. Once you understand (or have the ability to model) the relationships, you will be able to identify “the optimum” as a byproduct. Even more than that: You will be able to identify multiple optima related to different goals or scenarios – based on *one* dataset.

## How do you actually quantify these properties?

Often, it is much more challenging to identify appropriate and reliable methods for quantifying the above mentioned characteristics. However, this should be considered the most critical point in setting up experimental plans. Only characteristics that can be determined in a reliable, repeatable and precise manner should be used in a “characterization”.

Another aspect to note is *consistency*. Stick to your chosen methods, even if you find out after a certain number of experiments, that your chosen method is not absolutely perfect. The idea behind this potentially controversial approach is the following: Assuming that your method inappropriately introduces a certain bias (e. g., a miscalibrated instrument), accept this deviation and keep in mind the challenge or goal of the optimization task. As previously stated, this is usually the identification of the maximum and minimum values of certain characteristics. As sketched in [Figure 3](#9783111334578_003104.xhtml_b_9783111334608-010_fig_002), the erroneous quantification will *not* compromise your overall conclusion. In short: *If you are doing it “wrong”, make sure you are doing it consistently wrong.*[²](#footnotes.xhtml_fn_20)

![](graphic/converted/b_9783111334608-010_fig_002.jpg)

Figure 3 Because experimental error is inherent in measurements, the “true” value is all too often not immediately accessible. Staying within the limits of a characterization approach, preserving the same trend between true and measured values across samples is more relevant.

This also comes with the revelation that the collectivity of formulation experiments holds more information than a singular experiment.

For our consideration, we *choose* to use the measurable characteristics listed in [Table 2](#9783111334578_003104.xhtml_b_9783111334608-010_tab_001) as proxies for our so far only loosely defined targets.

Table 2Overview of measurable characteristics used as proxies for potential targets of optimization.

| Target feature | Measured proxy |
| --- | --- |
| good workability | viscosity as measured under defined conditions |
| strong adhesive power | pull-off strength value |
| short curing times and | heat flow calorimetry parameter |
| low cost | sum of component fractions multiplied by unit cost |

## How to store and access the data?

In many cases, relying on an ordered folder structure to store experimental results and compositions is still a valid option. This comes with the benefit of considerable amounts of freedom on the one hand, but on the other hand it requires some critical thinking in terms of

*   How many (sub)folders are required?

*   What is the relationship between the individual files?

*   Can the experiments be uniquely identified?

In the example used throughout this book, the unique identification of experiments is provided by the central file *composition.xlsx*. There are probably more sophisticated solutions than using a simple Microsoft^® Excel^® file to organize experiments in larger series. Nevertheless, there are certain advantages to using this approach, keeping in mind the main purpose of this type of file: to provide unique identification of experiments. Given the following easily memorable conditions, using this approach will speed up your daily processing routines:

*   Each variable is stored in its own column (top down).

*   Each observation or “experiment” is stored in its own row (left to right).[³](#footnotes.xhtml_fn_21)

*   Do not merge cells.

*   Do not use mixed value types in one column.[⁴](#footnotes.xhtml_fn_22)

*   Include units to the column headers where applicable.

*   Avoid special characters in column headers when possible.[⁵](#footnotes.xhtml_fn_23)

Any other system that provides *unique* identification of sample composition, sample processing and the corresponding results is sufficient.

Given the unique identification of experiments, we only need to “attach” the measured quantities. To keep things as simple as possible, just resume the identification in the respective subfolders. An overview of the suggested folder structure is given in [Figure 4](#9783111334578_003104.xhtml_b_9783111334608-010_fig_003).

![](graphic/converted/b_9783111334608-010_fig_003.jpg)

Figure 4 Suggested folder structure.

In the given example, our sample identification numbers begin with *P23_X_* followed by a three digit decimal number.[⁶](#footnotes.xhtml_fn_24) This implicitly assumes that no more than 999 experiments will be covered within the scope of this example project. If you are under the impression that this number is not sufficient for your project, feel free to opt for a four- of five- digit number at the end of the identification number.[⁷](#footnotes.xhtml_fn_25)

# 8 Having the overall concept sketch in mind

## Problem

When dealing with the details outlined in the following chapters, it can be challenging, especially for, but not limited to, natural scientists, to loose sight of the “bigger picture“.

## Context

Typically, R&D scientists are not software developers. And that’s fine. Nevertheless, certain skills of the latter are certainly helpful when it comes to dealing with the partially “large[¹](#footnotes.xhtml_fn_26)” volumes of data obtained from conducting natural science experiments.

## Solution

At a very high level, the Data – Information – Knowledge – Wisdom (DIKW)-pyramid[²](#footnotes.xhtml_fn_27) as sketched in [Figure 8.1](#9783111334578_003430.xhtml_b_9783111334608-011_fig_001) is a helpful model for the scientific process. *Data* is the foundation on the way to *wisdom*. However, it is not exclusively in this first and essential step, where the critical role of R&D scientists shines through. It is only in these stages that they are likely to be most valuable, assuming the *data-driven* approach you are embarking on. Scientist have both the training and the instinct for identifying the appropriate means of characterizing substances and drawing meaningful information from them.

*How* this extraction of information from experimental data and the building of a larger scale model can be achieved effectively will be the main topic of the following pages. The key idea here is to provide natural scientists with additional tools in the proverbial belt to help them perform repetitive tasks more efficiently and subject to less individual error.

Again, the aim here is to contribute to a more efficient way of *how* scientists can handle their workload, rather than to change the things scientists do. Overall, the techniques presented here are intended to help R&D scientists become even better R&D scientists by leveraging the benefits of some coding to speed up routine processes, thereby freeing up time for more value-added tasks.

![](graphic/converted/b_9783111334608-011_fig_001.jpg)

Figure 8.1 Sketch of the DIKW-pyramid. Each level of the pyramid adds value based on initial data, and can be used to answer high-level questions. Importantly, the higher level cannot be reached without a solid foundation from the lower levels.

Whenever you feel that a chapter herein is “too much”, take a step back and find out if the topic covered therein is helpful for the *scientific* topic you are trying to solve. Everything presented here is merely a means to an end. If the proposed concept does not support, enable or speed up our process, this chapter may not have been written for the use case you are working on.

# 9 Initializing a project with poetry

## Problem

You want to set up a project for easily sharing with your community. For more details on the sharing aspect, see the outline in Concept [12](#9783111334578_004044.xhtml_b_9783111334608-015).

## Context

To avoid the common pitfall of “... but it works on my machine” *dependency management* needs to be taken care of properly. In the following, a tool to support this process is presented.

## Solution

The poetry package is a dependency management and packaging tool for Python. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you. Poetry provides a lockfile to ensure repeatable installs, and can build your project for distribution.[¹](#footnotes.xhtml_fn_28)

Note that poetry should always be installed in a dedicated virtual environment to isolate it from the rest of your system. Under no circumstances should it be installed in the environment of the project that is to be managed by poetry. This ensures that poetry’s own dependencies are not accidentally updated or uninstalled.

Ideally, a project using poetry should be created from scratch. Therefore, open the *Anaconda Prompt* and navigate to the folder, where the package concepts_use_case shall be created. To achieve this, run

![](graphic/converted/b_9783111334608-012_fig_001.jpg)

in the command line. The resulting folder structure is shown in [Figure 9.1](#9783111334578_003520.xhtml_b_9783111334608-012_fig_001).

## Discussion

![](graphic/converted/b_9783111334608-012_fig_002.jpg)

Figure 9.1 Folder structure of the concepts_use_case package created with the poetry new command.

The resulting structure contains

*   a *concepts_use_case* folder including an *__init__.py*-file: This is where the source code of the modules to be developed will live. You can also create additional subfolders corresponding to submodules.

*   a *test* folder including an *__init__.py*-file: This is the location suggested by poetry for adding tests of the developed modules (see also Concept [15](#9783111334578_004606.xhtml_b_9783111334608-018))

*   a *README.md* file which is used to share basic information about the purpose of the package, installation guidelines, notes and additional topics worth sharing related to the project, and

*   the *pyproject.toml* file: This is file is the most important result of this initialization process. It orchestrates your project and its dependencies. Right now, it looks like this:

To add additional dependencies to the project, use the poetry add command with the package you want to use in your project. This will

*   modify the *pyproject.toml* file to incorporate the package name and version constraints of the added package, and

*   automatically find a suitable version constraint and install the package and its dependencies.

## Further reading

For more information on basic use[²](#footnotes.xhtml_fn_29) of and managing dependency specifications[³](#footnotes.xhtml_fn_30) via poetry, please refer to the online documentation.

# 10 Tracking the environment

## Problem

You want to track the virtual environment using version control.

## Context

So far, we have created a defined “Python plus packages” combination using conda virtual environments. We have also defined our *Concepts-Use-Case* repo, i. e., the location for storing files relevant for our project. Now it’s time to combine these two worlds.

## Solution

Open the *Anaconda Prompt* and activate the concept environment via

![](graphic/converted/b_9783111334608-013_fig_001.jpg)

Next, we navigate to the local path of the synchronized repo and export the environment information to a *.yml*-file via

![](graphic/converted/b_9783111334608-013_fig_002.jpg)

The first line changes the directory to the environment path. The second command exports the environment properties to the *concepts.yml* file. In *GitHub Desktop* we see that the file *concepts.yml* has appeared in the list of tracked changes. To make it effective, we follow the commit and push workflows.

## Discussion

In the previous steps, we compiled the information on how to build the virtual environment in the *concepts.yml* file and made it subject to version control in the *Concepts-Use-Case* repo. This allows the environment to be restored at a later date and consequently the code to be developed in the future to be re-run – making your current efforts future-proof.

Keep in mind to update the exported *.yml* file regularly after installing additional packages or updating already installed packages.

Alternatively, *.yml* files can also be obtained from the *Environments* section of *Anaconda Navigator* using the *Backup* function. Conversely, a virtual environment can be recreated from a given *.yml* file using the *Import* function (see [Figure 10.1](#9783111334578_003721.xhtml_b_9783111334608-013_fig_001)).

![](graphic/converted/b_9783111334608-013_fig_003.jpg)

Figure 10.1 Screenshot of the *Anaconda Navigator* showing the options for exporting and importing environment information via *yml*-files using the “Backup” and “Import” functions, respectively.

# 11 Getting your paths right

## Problem

You need to locate files and folders in a particular folder structure.

## Context

As mentioned earlier, relying on an organized folder structure can serve as an appropriate way to manage the experimental data generated by a (small- to medium-sized) research project. In a way, it can be thought of as “a poor man’s database”.

But even if you are fortunate enough to have a database available in your institution, there might be that one case where you will not be able to fit in. Be it a certain type of experiment (not yet) available on the system, or just some auxiliary experiment or side consideration made for certain compositions. Under these circumstances, simply use the information provided by the database as a replacement for the *composition.xlsx* referred to in the introduction to this section as your source of identification numbers.

## Solution

Use Python’s object oriented file system module pathlib.

![](graphic/converted/b_9783111334608-014_fig_001.jpg)

Listing 11.1  Using pathlib for managing directories.

## Discussion

The pathlib module offers classes representing file system paths with semantics appropriate for different operating systems.[¹](#footnotes.xhtml_fn_31)

Navigating one folder level up is as easy as assessing the parent attribute of the path variable. In our case, we want to take a closer look at the contents of the _data folder, which contains our experimental results. To navigate there, the variable path_parent is extended by the separator \ and the string _data.

At the time of writing this piece of code, iterating this path’s contents using the iterdir method only returned the folder *_raw*. The implicitly defined variable e is of type pathlib.WindowsPath. Relying on the is_dir method, confirms that *_raw* is a directory path.[²](#footnotes.xhtml_fn_32)

But that’s not what we actually wanted. Rather, we intended to get an overview of all files in the *_data* folder, i. e.,  parsing all the possible subfolders. To accomplish this, we use the rglob method, which recursively returns all existing files (of any type, including directories) that match a given relative pattern. Using *** as the search pattern will list all file and directory paths. To truncate the actual informative printout, we apply either the name or stem attributes, which return the final path components with and without the last suffix, respectively.

## Further reading

See the pathlib’s documentation for a comprehensive overview of corresponding functions of the os and pathlib packages.[³](#footnotes.xhtml_fn_33)

# 12 Preparing to share

## Problem

You want to be able to easily share the functions and classes you develop as part of a particular project with colleagues or with another project you are working on – not necessarily now, but it’s good to plan ahead.

## Context

Assuming that you are working in a field of natural scientific R&D where certain tasks are recurring, it is often beneficial to “take the infamous step back”, identify common subtasks and break them down into smaller pieces. After some contemplation, you might find that an aspect you are working on in this particular project is relevant also to other parts of your work, or may be relevant to some of your colleagues. As indicated in the problem statement at the beginning of this section, this is not necessarily obvious right from the start of a certain activity. The goal of the present concept, therefore, is to be well prepared in the event that you are struck by this revelation.

## Solution

The suggested solution is to use poetry[¹](#footnotes.xhtml_fn_34) for Python packaging and dependency management. It is a highly valuable tool for the entire workflow of developing, building, and publishing Python-packages.

As introduced in Concept [9](#9783111334578_003520.xhtml_b_9783111334608-012), a *pyproject.toml* is at the heart of all the poetry-associated processes. It contains, among other things, information about the package to be developed, the version number, the author and the required package information, as shown in code section [12.1](#9783111334578_004044.xhtml_b_9783111334608-015_fig_001).

![](graphic/converted/b_9783111334608-015_fig_001.jpg)

Listing 12.1  pyproject.toml

This type of file collects all the information poetry requires to build, distribute, and publish your package.

The *pyproject.toml* can be generated

*   either using the poetry new command from the console, navigating to the target folder from scratch (see Concept [9](#9783111334578_003520.xhtml_b_9783111334608-012)),

*   or using the poetry init command from the console, navigating to the target folder already holding some files.[²](#footnotes.xhtml_fn_35)

## Discussion

The previously introduced poetry new and poetry init commands differ in some aspects. The main difference is that it does not create the helpful folder structure, but only a *pyproject.toml* file as specified in [Figure 12.1](#9783111334578_004044.xhtml_b_9783111334608-015_fig_002).

![](graphic/converted/b_9783111334608-015_fig_002.jpg)

Figure 12.1 Screenshot of the highlighted *pyproject.toml* file within a Python project folder.

In order to mimic the behavior of the poetry new command, just add the directories *tests* and *concept_use_case*[³](#footnotes.xhtml_fn_36) each containing an empty *__init__.py* file to yield the folder structure shown in [Figure 12.2](#9783111334578_004044.xhtml_b_9783111334608-015_fig_003).

![](graphic/converted/b_9783111334608-015_fig_003.jpg)

Figure 12.2 Folder structure of the package created with poetry new.

Having this structure at hand, organizing your project and considering testing (see Concept [15](#9783111334578_004606.xhtml_b_9783111334608-018)) will facilitate building your package.

To finally build your package, simply navigate to the folder containing the *pyproject.toml* file and run poetry build. This command will create another folder (see [Figure 12.3](#9783111334578_004044.xhtml_b_9783111334608-015_fig_004)) named *dist* holding both the *.whl* and *.tar.gz* ready to be installed and shared as known from [https://pypi.org/](https://pypi.org/).

![](graphic/converted/b_9783111334608-015_fig_004.jpg)

Figure 12.3 Running poetry build inside a folder containing a *pyproject.toml* file will create a *dist* folder containing the *source* and *wheel* files.

## Further reading

For more information on how to publish packages using poetry to either public or private repositories, please refer to the documentation[⁴](#footnotes.xhtml_fn_37) and Concept [45](#9783111334578_010704.xhtml_b_9783111334608-054) and Concept [46](#9783111334578_010851.xhtml_b_9783111334608-055).

# 13 Writing convenience functions

## Problem

In your daily work, certain tasks are recurring, such as locating the folder containing experimental data. You don’t want to spend time on repetitively writing the same code over and over again.

## Context

Repeatedly writing code for basic tasks such as described above in multiple scripts or pieces of code is both tedious and error-prone. It is also a violation of the *Don’t repeat yourself (DRY)*-principle of software development.[¹](#footnotes.xhtml_fn_38)

## Solution

Collect this kind of convenience functions in a dedicated module of your package. Typical names might be *utils* or *helpers*. In our example, we want to define a function called get_data_path in the helpers module that returns the data folder as a pathlib.WindowsPath. A possible implementation is shown in code section [13.1](#9783111334578_004302.xhtml_b_9783111334608-016_fig_001).

![](graphic/converted/b_9783111334608-016_fig_001.jpg)

Listing 13.1  concepts_use_case/helpers.py

Using the function to identify the data path is then as easy as shown in code section [13.2](#9783111334578_004302.xhtml_b_9783111334608-016_fig_002). The path containing the data files is returned as the variable path_data by calling the function get_data_path from the helpers module.

![](graphic/converted/b_9783111334608-016_fig_002.jpg)

Listing 13.2  Concepts-Use-Case/_scripts/02_writing_convenience_functions.py

## Discussion

In the sense of this book, a *convenience function* refers to defining a shorthand version of an action that you expect to do, or that you already perform multiple times across various pieces of code, as a function. Typical examples include, but are not limited to

*   checking for the existence of folders and/or files,

*   checking the validity of file extensions within a folder,

*   validating the hierarchy within a folder against a given assumption,

*   validating file names,

*   parsing file names to identify patterns,

*   ...

The list can be extended. Also note that these functions can easily be converted to methods if you want to opt for an *object oriented* approach in handling measurements corresponding to individual samples.[²](#footnotes.xhtml_fn_39)

# 14 Using TOML files for configuration

## Problem

You want to define a configuration file in a Python-friendly way.

## Context

Information about user or project preferences and (user-specific) settings can be handled using configuration files. *Configuration* can, e. g., refer to preferred colors, line widths in scientific plots, font types or sizes, and much more associated with, e. g., a particular user or group of users. To manage the changes required going from one user to another, configuration files are an invaluable tool.

## Solution

Build a Tom’s Obvious Minimal Language (TOML) file that is “easy to parse into data structures in a wide variety of languages”.[¹](#footnotes.xhtml_fn_40) Interfacing with TOML-files is enabled via the packages tomli[²](#footnotes.xhtml_fn_41) or tomllib.[³](#footnotes.xhtml_fn_42)

![](graphic/converted/b_9783111334608-017_fig_001.jpg)

Listing 14.1  Parsing the TOML file *settings.toml*.

Switch to UserB in code section [14.1](#9783111334578_004457.xhtml_b_9783111334608-017_fig_001) and check the corresponding result plot.

## Discussion

The parameters, options, settings and preferences applied to operating systems, infrastructure devices and applications as defined in a configuration file can be quite diverse in their nature. Relevant use cases in the world of natural scientific R&D are manifold. To illustrate the use of TOML configuration files, consider the following potential applications.

*   You are collecting continuous experimental data for multiple samples using various methods. The samples should be displayed in the same color “across methods”. The color mapping can be achieved using a TOML file.

*   You are collecting experimental data along with a “reference”. The reference data should be displayed in a less conspicuous color and opacity in the sense of the often-cited “guide to the eye”. The appearance of “references” can be adjusted using a TOML file.

*   You are attempting to log in to a password-protected database or cloud-based storage solution for experimental data using your credentials, e. g., the combination of username and password. To avoid typing the username and password over and over again, they can be stored *locally* within a TOML file and parsed by a piece of code for interfacing with the data source.[⁴](#footnotes.xhtml_fn_43)

## Further reading

The tomli-w package is the write-only counterpart of tomli, providing dump and dumps functions.[⁵](#footnotes.xhtml_fn_44) As tomli is intended to be minimal, it does not include write capability, since most TOML use cases are interpreted as read-only.

# 15 Getting used to testing

## Problem

You want to ensure that functions perform and fulfill actions as intended. This should be true for different inputs specified via variables and keywords.

## Context

Sometimes, functions do not behave as initially planned. Reasons for this unexpected behavior include:

*   The function is actually incapable of doing what was intended.

*   The function is unable to perform the intended actions given the specific input.

Obviously, you want to distinguish between these two scenarios and find a solution as quickly as possible.

## Solution

Use the pytest-package to test your code. The key idea is to compare (return) values that occur during function execution with your expectations. If a test passes, your code behaves as you expected at least for these specific test cases.

To use the pytest package, we need to install it in our example environment *concepts*. Therefore, we open the *Anaconda Prompt*, activate the *concepts* environment, and add the dependency using poetry as outlined below.

![](graphic/converted/b_9783111334608-018_fig_001.jpg)

These steps will update the *pyproject.toml*-file. The pytest-package is now listed in its dependencies section, as shown in [Figure 15.1](#9783111334578_004606.xhtml_b_9783111334608-018_fig_001).

![](graphic/converted/b_9783111334608-018_fig_002.jpg)

Figure 15.1 Screenshot of the customized TOML file listing pytest in the dependencies section.

The code section [15.1](#9783111334578_004606.xhtml_b_9783111334608-018_fig_002) below shows a basic example of using pytest. To focus on the testing idea, we start by defining the function to be tested, my_add_function within the file. In it’s simplest application, it may be used to add two integers *a* and *b*. This behavior is tested via the function test_f. Taking another look at my_add_function, it can also be used to add and subtract float numbers from each other. To ensure this behavior for some more cases, we define the function test_f_multi and *parametrize* it to test for multiple cases “in one go”.

![](graphic/converted/b_9783111334608-018_fig_003.jpg)

Listing 15.1  Example showing the basic use of pytest via the file test_code.py.

To finally run the test, we navigate to the folder of the file test_code.py and run the pytest command in the console (see [Figure 15.2](#9783111334578_004606.xhtml_b_9783111334608-018_fig_003)).

![](graphic/converted/b_9783111334608-018_fig_004.jpg)

Figure 15.2 Screenshot of the console after executing the pytest command. Success is confirmed by the “6 passed” message.

Modify the my_add_function to return an integer value and rerun pytest.

## Discussion

The pytest framework makes it easy to write small, readable tests, and can scale to support complex functional testing for applications and libraries.[¹](#footnotes.xhtml_fn_45) Certainly, this package has a lot more to offer than shown in the few lines above.

Running pytest without mentioning a file name will run all files of the format *test_*.py* or **_test.py* in the current directory and subdirectories.

While pytest is mostly used for API testing, it’s application is also beneficial in the realm of natural sciences. Potential use cases include testing the parsing of experimental result files from different generations of instruments or control software versions. Additionally, exported files can be modified and adapted by the respective users. In order to ensure a proper functioning of your envisioned functions, pytest can be an essential tool for you.

## Further reading

More detailed introductions to testing with pytest are available in online tutorials[²](#footnotes.xhtml_fn_46) and in the project’s documentation.[³](#footnotes.xhtml_fn_47)

# Interfacing with common data formats

Experimental data comes in many forms. Depending on the setup and devices used, the results may be in the form of *xlsx*, *csv*, *txt* or others.

The following chapters present approaches for interfacing with files of each type.

In all cases, the key idea is to treat the respective file as a data source, extract the parts that are considered relevant, and compress them into a table.

# 16 Reading Excel files

## Problem

You want to parse the contents of an Excel file.

## Context

Numerous experimental devices provide the ability to export results to an Excel-type format. This is true for analysis methods across the analytical spectrum from thermal analysis to physical characterization to spectroscopy and wet chemical methods.

In addition to the wealth of scientific methods, there are numerous sub-types of Excel files such as the older *xls* files. Irrespective of their experimental source and precise place in the evolution of Excel-type files, they can be considered tabular if a (more or less large) part of the file content is discarded.

## Solution

Use the read_excel function from pandas to parse Excel files. By specifying the appropriate keywords, tabular data can be extracted from the respective source files in the *intended*, i. e., tabular form.

In the simplest case, data can be parsed from an Excel file using a functional approach, i. e., by calling the read_excel function and specifying the appropriate keywords. Therefore, it is recommended to open the file in Microsoft^® Excel^® or any other spreadsheet tool and take a look at the relevant parts (see [Figure 16.1](#9783111334578_004883.xhtml_b_9783111334608-020_fig_001)). The extraction of the contents of the raw data sheet in tabular form is demonstrated in code section [16.1](#9783111334578_004883.xhtml_b_9783111334608-020_fig_002).

![](graphic/converted/b_9783111334608-020_fig_001.jpg)

Figure 16.1 Screenshot of the opened Microsoft^® Excel^® file to identify the parts considered relevant.

![](graphic/converted/b_9783111334608-020_fig_002.jpg)

Listing 16.1  Reading the contents of an Excel file using the functional approach.

In addition, an object-oriented approach can be used to parse Excel files via pandas. This will be demonstrated in the following. The keywords of the call in the parse-method match the keywords used in the above case. Again, the data can be transferred to a tabular pd.DataFrame as shown in code section [16.2](#9783111334578_004883.xhtml_b_9783111334608-020_fig_003).

![](graphic/converted/b_9783111334608-020_fig_003.jpg)

Listing 16.2  Reading the contents of an Excel file using the object oriented approach.

## Discussion

Typical sources of errors and/or unexpected behavior include the use of the following keywords in the pd.read_excel function:

*   *decimal* defines the character to use as the decimal separator. Use the comma for European style data.

*   *engine* is used to interface with the various Excel-type formats available, such as *xlsx, xls ,odf, ods, odt*.

*   *header* defines the zero-indexed row number to use as the column header of the resulting pd.DataFrame.

## Further reading

The full documentation of the read_excel function is available on [https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html).

# 17 Reading text files

## Problem

You want to parse the contents of a text file.

## Context

Numerous experimental devices provide the ability to export results to a text-type format. This is true for analysis methods across the analytical spectrum from thermal analysis to physical characterizations to spectroscopy and wet chemical methods.

In addition to the wealth of methods, there are plenty of sub-types of text files such as *csv* files. Further complexity is introduced by machine vendors creating other file types with custom extensions. To check if you are indeed dealing with a text-type file, try opening the target file with a text editor of your choice.[¹](#footnotes.xhtml_fn_48)

Unlike the previously discussed Excel-type result files (see Concept [16](#9783111334578_004883.xhtml_b_9783111334608-020)) obtained from experimental devices, text files do not necessarily come in a tabular format that can be easily converted to the desired pd.DataFrame structure.

## Solution

There are at least two ways to parse the contents of a text file, as shown below.

The first one relies on using the read_csv-function of the pandas package. By specifying the appropriate keywords, tabular data can be extracted from the respective source files in the *intended* form. This requires a tabular data block at a known location within the source file. In the example shown in [Figure 17.1](#9783111334578_005063.xhtml_b_9783111334608-021_fig_001) and code section [17.1](#9783111334578_005063.xhtml_b_9783111334608-021_fig_002), we assume that this data block starts at line 17.

![](graphic/converted/b_9783111334608-021_fig_001.jpg)

Figure 17.1 Screenshot of the opened *csv* file to identify the parts that are considered relevant.

Change the line number declared as header to values other than 16 and check the consequences.

![](graphic/converted/b_9783111334608-021_fig_002.jpg)

Listing 17.1  Reading the contents of a text file using the functional approach.

The second approach to parsing text data relies on initially reading the file contents as strings and then doing some subsequent processing on these readings. The contents variable created here is a list of strings. In order to identify the “data block” in this approach, we need to specify the column separator (which is the same as in the previous method) and set our expectation for the number of columns within a data row. Here, we want a data row to consist of precisely eight columns. The last lines of code section [17.2](#9783111334578_005063.xhtml_b_9783111334608-021_fig_003) demonstrate how the list of data rows from the original text file is converted into a pd.DataFrame.

![](graphic/converted/b_9783111334608-021_fig_003.jpg)

Listing 17.2  Reading the contents of a text file as string.

## Discussion

Typical sources of errors and/or unexpected behavior include the use of the following keywords in the read_csv function:

*   *decimal* defines the character to be used as decimal separator. Use the comma for European style data.

*   *encoding* defines the encoding to use when reading or writing.[²](#footnotes.xhtml_fn_49)

## Further reading

The full documentation for the read_csv function is available on [https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html).

# 18 Reading text from Word files

## Problem

You want to parse the contents of a Word file.

## Context

Along with Microsoft^® Excel^® and Microsoft^® Power Point^®, Microsoft^® Word^® remains a frequently used tool for the documentation of experiments. Thanks to its ease of use and its many formatting and highlighting capabilities, it can – under certain circumstances – be an appropriate choice for documenting experimental processes in text form.

Historically, it was common practice to collect numerous protocols of exactly the same format to document the compositions and behaviors within, e. g., concentration series. For ease of use, documentation templates in a Word format can be applied to support this type of workflow. In this and the following concept (see Concept [19](#9783111334578_005465.xhtml_b_9783111334608-023)), the parsing of the contents of individual Word files is demonstrated.

In addition, the contents of these file types can be formatted as (among other things) text or tables.[¹](#footnotes.xhtml_fn_50) Each of these can be parsed and compiled for further analysis.

## Solution

To parse the textual content of Word files, the *python-docx*[²](#footnotes.xhtml_fn_51) package is a good starting point.

A screenshot of the Word file to be parsed in given in [Figure 18.1](#9783111334578_005236.xhtml_b_9783111334608-022_fig_001). On a high level, it contains some text outside the table and some more text inside the cells of the table.

![](graphic/converted/b_9783111334608-022_fig_001.jpg)

Figure 18.1 Screenshot of the Microsoft^® Word^® file containing text and tabular data as an example of an experimental protocol.

Here we want to extract the *text* part of the Word document. As shown in code section [18.1](#9783111334578_005236.xhtml_b_9783111334608-022_fig_002), a new docx.document.Document object is instantiated based on the file path. The content is accessible through the text attribute of the paragraphs. In order to obtain the content of the file as a single string, the text of the paragraphs can be combined as demonstrated in code section [18.1](#9783111334578_005236.xhtml_b_9783111334608-022_fig_002).

![](graphic/converted/b_9783111334608-022_fig_002.jpg)

Listing 18.1  Reading the contents of the Microsoft^® Word^® file *sample.docx* using the python-docx-package.

## Discussion

While Microsoft^® Word^® may not seem like the most obvious choice for documenting experiments, it comes along with some positive aspects to take into account. Assuming that you are required – for whatever reason – to provide a highly polished documentation of an experimental process, including specific formatting requirements, Microsoft^® Word^® might actually be a *natural* choice for this purpose, since it is available on most notebooks and used throughout research facilities “at no additional cost” to the user and is intuitive to use. It allows for formatting and a vast amount of flexibility to account for the specifics of a particular experiment. Also, the separation between textual and tabular data can be clearly drawn. Furthermore, the ability to easily create templates to be filled in later is appealing to many.

The trouble begins when the format of a template changes during the course of an experiment. Assuming that a set of experiments will not be too exhaustive[³](#footnotes.xhtml_fn_52) and will not take too much time, so that you are confident that you can work with *this* template, Word files can be a perfectly fine type of documentation.

Additionally, the recent availability of Artificial Intelligence (AI) can even contribute to the role of Microsoft^® Word^®-like files for documenting experimental results in a textual form. The collected text in combination can, e. g., be submitted to an AI tool to summarize or transform the content in a certain way.

## Further reading

An alternative method for collecting the contents of a Microsoft^® Word^® file is based on the packages zipfile and ElementTree.[⁴](#footnotes.xhtml_fn_53) The use of the packages docx2txt, docx, and docx2python is also recommended.[⁵](#footnotes.xhtml_fn_54)

# 19 Reading tables from Word files

## Problem

You want to parse the tabular contents of a Word file.

## Context

As mentioned in the previous concept (see Concept [18](#9783111334578_005236.xhtml_b_9783111334608-022)), Microsoft^® Word^® files can be used to document experimental procedures and results in great deatil and rich formatting.

Besides comments and descriptive text, tabular data is an integral part of scientific data handling. Examples include tables describing the composition of formulations and collections of characteristic parameters corresponding to those formulations. In the following, the extraction of tabular data into a pd.DataFrame from the sample Microsoft^® Word^® *sample.docx* file will be demonstrated.

## Solution

As in Concept [19](#9783111334578_005465.xhtml_b_9783111334608-023), we rely on the python-docx[¹](#footnotes.xhtml_fn_55) package to parse the contents of a Word file.

Here we want to extract the *tabular* part of the Word document. As shown in code section [19.1](#9783111334578_005465.xhtml_b_9783111334608-023_fig_001), a new docx.document.Document object is instantiated based on the path of the Microsoft^® Word^® file. From this, docx.table.Table objects can be drawn one by one. In the present example file, we will focus on the first table. Finally, the contents of the table cells are combined into a pd.DataFrame (see [Figure 19.1](#9783111334578_005465.xhtml_b_9783111334608-023_fig_002)), the target structure for many of the considerations throughout this book.

![](graphic/converted/b_9783111334608-023_fig_001.jpg)

Listing 19.1  Reading the tabular contents of the Microsoft^® Word^® file *sample.docx* using the python-docx-package.

![](graphic/converted/b_9783111334608-023_fig_002.jpg)

Figure 19.1 Conceptual extraction and combination of table contents across multiple Microsoft^® Word^® source files to create an “overall” table.

## Discussion

To ensure the extraction of the same type of tables across multiple Microsoft^® Word^® files, they need to be built according to the same principles, i. e.,  having the same number and names of columns to keep things simple. For example, the first table in a Word document could contain information about the composition and the second table in a Word document might contain information about particle size characteristics. To allow for easy concatenation of tables collected across multiple files, the tables should have the same number of columns and, most importantly, the same column names.[²](#footnotes.xhtml_fn_56)

# 20 Reading PDF files

## Problem

You want to parse the contents of a PDF file.

## Context

There’s a variety of experimental devices that have the ability to create reports in PDF format. This practice ifs often encountered in the field of service analytics, as carried out by central analytics departments of larger research facilities.

In this scenario, (internal) clients or customers provide one or multiple samples to an analytics team requesting to perform a characterization according to a specific Standard Operating Procedure (SOP). From the client’s perspective everything[¹](#footnotes.xhtml_fn_57) is known, except the experimental values corresponding to the individual samples.

The report resulting from this analysis request may be in the form of a PDF for documentation purposes[²](#footnotes.xhtml_fn_58) summarizing information on instrument settings, tables of experimental raw data, and characteristics derived from the latter.

As these types of reports are regularly generated by automated processes or by software that comes with the experimental equipment, they can be parsed – at the receiving end – to extract *data* and *information* (see Concept [22](#9783111334578_005963.xhtml_b_9783111334608-026)).

## Solution

The PyPDF2-package[³](#footnotes.xhtml_fn_59) provides a convenient way for reading the textual content of a PDF file into a str variable.

As shown in code section [20.1](#9783111334578_005622.xhtml_b_9783111334608-024_fig_001), a PyPDF2._reader.PdfReader object is generated by specifying the path to the PDF. Using a simple for-loop, the textual content of each page is extracted and appended to the text variable of type string.

![](graphic/converted/b_9783111334608-024_fig_001.jpg)

Listing 20.1  Reading the contents of a PDF file using the PyPDF2 package.

Concept [22](#9783111334578_005963.xhtml_b_9783111334608-026) demonstrates how to extract the desired pd.DataFrame structure from this *str*-type variable using regular expressions.

## Discussion

There are certainly a number of packages available on The Python Package Index (PyPI) that are capable of parsing PDF-files. For the process of parsing the textual content of a PDF and transforming this content considered relevant into a pd.DataFrame for further processing described here, combining the packages PyPDF2 and re has proven to be reliable and sufficiently powerful.

## Further reading

PyPDF2 is a free and open source pure Python PDF library capable of splitting, merging, cropping, and transforming the pages of PDF files. It can also add custom data, viewing options, and passwords to PDF files. PyPDF2 can also retrieve text and metadata from PDFs.[⁴](#footnotes.xhtml_fn_60)

Alternative packages for working with PDF files include PyMuPDF[⁵](#footnotes.xhtml_fn_61) and pikepdf.[⁶](#footnotes.xhtml_fn_62)

# 21 Parsing website contents

## Problem

You want to parse the (tabular) content of a website.

## Context

There are many lists on the Internet that are relevant to scientists in research and development. Many of them are related to regulatory issues.

One example is the so-called *Candidate List of Substances of Very High Concern for Authorisation*.[¹](#footnotes.xhtml_fn_63) This list published by the European Chemicals Agency (ECHA), is updated regularly and can have serious consequences for the direction of a scientist’s research due to the legal implications associated with it.

In short, if a substance you are working with in the lab appears on this list, you will no longer be allowed to use it in commercial products above a certain threshold concentration. In an industrial research setting, this comes along with requirements to inform customers, partners and – most importantly for us scientists – future focus areas of research. So you definitely want to know, that the list has been extended.

## Solution

Use the read_html-method of pandas to parse the tabular content of websites. Given the url, the method returns a list of pd.DataFrames contained on the website. According to code section [21.1](#9783111334578_005801.xhtml_b_9783111334608-025_fig_001), we select the first DataFrame on this page as our content of interest.

![](graphic/converted/b_9783111334608-025_fig_001.jpg)

Listing 21.1  Reading tabular contents of a html website.

Checking the resulting pd.DataFrame we see, that is does not contain the full set of 235 entries referenced in the table header (see [Figure 21.1](#9783111334578_005801.xhtml_b_9783111334608-025_fig_002)).

![](graphic/converted/b_9783111334608-025_fig_002.jpg)

Figure 21.1 Screenshot of the ECHA Candidate List on the official website.

Why is this the case? Apparently, only 50 items are displayed on one page. To see the “next page”, we have to press the “Next” button at the bottom right. On clicking, we see a redirect to a much longer Uniform Resource Locator (URL). At a conceptual level, multiple parameters are appended to the base URL to redirect to the other parts of the table. By navigating through the pages, we see that the number after the “cur” parameter in the URL changes. In order to obtain the complete list of all chemicals, we collect the DataFrames corresponding to the individual URLs and finally combine them using the pd.concat method as shown in code section [21.2](#9783111334578_005801.xhtml_b_9783111334608-025_fig_003).

![](graphic/converted/b_9783111334608-025_fig_003.jpg)

Listing 21.2  Combining tabular contents of pd.DataFrames obtained from multiple html websites.

## Discussion

Web scraping, i. e., the collection of data available on the internet for specific purposes is a field of its own. In addition to technical aspects, there are also legal considerations to be made, especially if there’s an intention to use personal data for commercial purposes. This clearly should and cannot be main topic here.

As outlined above, some basic web scraping should be in the toolbox of a modern researcher to automate some – to be honest – tedious work such as looking up lists on various webpages and free up additional time for more creative and value-adding work.

## Further reading

A detailed introduction to approaches to *true* web scraping is given in *Web Scraping with Python*.[²](#footnotes.xhtml_fn_64)

On [https://realpython.com/beautiful-soup-web-scraper-python/](https://realpython.com/beautiful-soup-web-scraper-python/) a basic introduction to the bs4-package is provided. The latter aims to make it easy to scrape information from web pages.[³](#footnotes.xhtml_fn_65)

# 22 Leveraging regular expressions

## Problem

You want to extract *relevant*[¹](#footnotes.xhtml_fn_66) parts of unstructured text data.

## Context

Referring back to Concept [20](#9783111334578_005622.xhtml_b_9783111334608-024), where the textual data of the PDF-file was collected as a str-type variable, we set ourselves the task of extracting the table of experimental results as a pd.DataFrame. The latter can serve as the basis for further plotting and analysis steps.

Looking at the text data extracted from the PDF (see [Figure 22.1](#9783111334578_005963.xhtml_b_9783111334608-026_fig_001)), it is visually easy to identify the *data part*.

![](graphic/converted/b_9783111334608-026_fig_001.jpg)

Figure 22.1 The str variable to which regular expressions apply, as seen through a text editor.

## Solution

The re-package makes it easy to identify those visually apparent “data lines”. The general sequential steps are as follows:

*   Definition of a *pattern* to be searched for in the original string. This pattern defines how we expect a data line to appear in the text.

*   Looking for this pattern in the string and collecting the returned values as a list.

*   Building a pd.DataFrame based on the previously obtained list of values and pattern.[²](#footnotes.xhtml_fn_67)

![](graphic/converted/b_9783111334608-026_fig_002.jpg)

Listing 22.1  Leveraging regular expressions via the re package to identify experimental data values from a str-type variable and their transformation to a pd.DataFrame.

## Discussion

Regular expressions are certainly not the most intuitive way to extract information from text, but they are an extremely powerful tool. Compared to the typical use cases of regular expressions for validating postal codes, telephone numbers or email addresses, regular expressions for applications in natural scientific R&D are typically rather easy to write, as the source is usually highly structured – probably in a rather unexpected way.

In short, if is easy for you as a human reader to distinguish *data lines* from *information lines*, it should be fairly straightforward to translate this into one or multiple regular expression patterns.

## Further reading

Of course, there are considerations for using generative transformational models to build regular expressions.[³](#footnotes.xhtml_fn_68)

As natural scientists, however, typically like to understand how things are done and work, investing some time in understanding the basics of building regular expressions is far from a waste of time. For a more detailed description of how to build regular expressions for parsing natural science experimental result files see *Data Management for Natural Scientists*.[⁴](#footnotes.xhtml_fn_69)^,[⁵](#footnotes.xhtml_fn_70)

# 23 Writing to a database

## Problem

You want to collect data and information associated with a particular *object* in a database. This can be considered the reverse way of the process described in Concept [24](#9783111334578_006313.xhtml_b_9783111334608-028).

## Context

In a typical setting, the above mentioned “object” can be a formulation or mixture of compounds originating either from a chemical reaction, a physical mixture or a combination of both. *Information* related to the latter could be, e. g., insights into when it was created, by whom it was created, the project in connection with which is was created, or information on how much of the material has been created. Associated *data* can come in the form of experimental result files generated during the characterization using the numerous methods available. Here, *data* refers to the unprocessed files as obtained from the experimental equipment without further processing or user interference. Depending on the manufacturer and the type of analysis, these results may come in any file format, from text files (csv, txt) to binary files (pdf, xlsx, proprietary formats of individual machine vendors).

## Solution

To allow for a “sorting in” of data and information corresponding to an individual experiment, raw material, or mixture of raw materials, the creation of a database and the table it contains is demonstrated in code section [23.1](#9783111334578_006133.xhtml_b_9783111334608-027_fig_001).

A local SQLite-database[¹](#footnotes.xhtml_fn_71) named example.db is created to introduce the concept. Within this database, the *table* named *experiments* is defined. For display purposes, this table contains four columns:

*   The *id* column serves as the table’s primary key, i. e., it is unique within the table.

*   The *file_pdf_name* stores text-type values and serves to collect the names of the Binary large object (BLOB)-type data stored in the *file_pdf* column.

*   The *file_pdf* stores BLOB-type data such as unprocessed experimental raw data files obtained from analysis devices or images.

*   The *experiment_name* stores a human-readable name for the experiment.

![](graphic/converted/b_9783111334608-027_fig_001.jpg)

Listing 23.1  Creating a SQLite-database and a table within it for storing data and information corresponding to an object, e. g., a formulation or reaction composition.

Once created, we need to populate the experiments table with data and information related to our example experiments as described in code section [23.2](#9783111334578_006133.xhtml_b_9783111334608-027_fig_002). For convenience, we define an insert-function that takes the primary key, the name of the experiment, and the file to insert as arguments. The PDF files used in this example can certainly be exchanged for images, Microsoft^® Excel^® files, and other file types in real-world use cases.

![](graphic/converted/b_9783111334608-027_fig_002.jpg)

Listing 23.2  Writing data and information to the SQLite-database *example.db*.

## Discussion

In the above example, it is important to understand, that there is no processing involved in the sense of an extract transform load (ETL)-pipeline. The main focus is to store data obtained experimentally “as is”. But why should this be relevant to your daily work? First and foremost, it is a way to ensure flexibility for posterior analysis. Assuming you have access to an appropriate file parser, you’ll have the option of focusing on different aspects of the files’ content that you may not be currently aware of. You might be interested in the experimental data today, but in the metadata (What day was the measurement taken? Which user performed the measurement?) under different circumstances, especially when unexpected results occur. It is also a way to foster collaboration within research institutes or industrial research. Since researchers may have different perspectives or hypotheses about a particular effect or observation, they also might want to look at the same data in a (slightly) different way. Classical examples include the position of broad peaks in spectroscopy or the onset time, i. e., the time at which a *certain* slope is exceed in thermal analysis. Frequently, these slightly different ways of looking at the same set of data lead to the creation of numerous methods or SOPs in highly structured organizations. Due to the sheer number of them, maintaining them entails a considerable – probably gratuitously excessive – effort. Having the raw data available, each researcher can take a look at it according to his or her expertise and may find out that the differences from other points of view are smaller than expected.

## Further reading

Often, working on a single “flat“ table is sufficient for collecting only scientific data and information corresponding to individual samples to be analyzed. In situations where experimental results related to a sample should be connected to information about its composition, relationships between the individual tables have to be defined. The key ideas of building a relational database are summarized on [https://www.sqlitetutorial.net/sqlite-create-table/](https://www.sqlitetutorial.net/sqlite-create-table/).

# 24 Reading from a database

## Problem

You want to select *data* and *information* stored in a database associated with certain objects for further analysis. This can be considered the reverse way of the process described in Concept [23](#9783111334578_006133.xhtml_b_9783111334608-027).

## Context

Having “everything” in one place and easily accessible is one of the first and most important steps in conducting experimental research and being successful at it. Necessarily, “everything” relates exclusively to all the data and information collected in advance either experimentally or from other reliable sources.

To be more specific, we might be interested in all the experimental raw data collected using *method X* for all the samples within a particular project for further analysis. This further analysis could be – depending on the type of raw data – something like the identification of peak positions, calculation of integrals within a certain range, but also as easy as selecting defined values from a list. In this sense, the options are almost endless and mostly limited by the types of analyses you have in mind and the set of “conventionally applied” analyses within a given scientific domain. The key idea here is the following: By having access to the actual experimental raw data as obtained from the respective device (as xlsx, pdf, txt, csv, other proprietary formats), you’ll be able to ask and also answer questions retroactively, despite them *not* being the initial focus of your data collection and analysis efforts.

Storing experimental raw data files along with other information related to a formulation or reaction batch is one way of ensuring retrospective flexibility.

## Solution

The first approach to retrieving experimental raw data from the previously generated *example.db* relies on the sqlite3-package. After defining the path to which experimental data is retrieved from the database, the helper function write_to_file is defined in code section [24.1](#9783111334578_006313.xhtml_b_9783111334608-028_fig_001). It takes the binary data as stored in the database and writes it to a local file. From there, it is available for conventional further processing using scripts. The defined read-function takes the experiment’s identification number as an argument and saves the file to the local folder taking into account the information from within the database.

![](graphic/converted/b_9783111334608-028_fig_001.jpg)

Listing 24.1  Reading from the SQLite-database *example.db*.

Please note that this code snippet will run successfully only if the code from the previous Concept [23](#9783111334578_006133.xhtml_b_9783111334608-027) has been executed and the resulting SQLite database file *example.db* exists.

An alternative approach for reading the database contents and storing the results in local files is demonstrated in code section [24.2](#9783111334578_006313.xhtml_b_9783111334608-028_fig_002). It’s main difference is the dependency on the SQLAlchemy package. Accordingly, we build a query to get all the table contents via the variable results and define some printed output in addition to saving the experimental data as local files from within a for loop.

![](graphic/converted/b_9783111334608-028_fig_002.jpg)

Listing 24.2  Reading *data* and *information* from the SQLite-database *example.db*.

## Discussion

One of the benefits of SQLAlchemy comes in the form of its many convenience functions. If you are trying to figure out the structure of a table within a database, the functions get_table_names and get_columns are there to help. Also, the corresponding return values can be easily converted to pd.DataFrames for further inspection.

Most importantly, SQLAlchemy is not limited to SQLite-databases. It also allows for connecting to other dialects.[¹](#footnotes.xhtml_fn_72) All dialects require the installation of an appropriate DataBase Application Programming Interface (DBAPI) driver. Included dialects are PostgreSQL, MySQL, MariaDB, SQLite, Oracle and Microsoft SQL Server.

## Further reading

The SQLAlchemy package provides certain more advanced query functionality as shown above as its goal is none other than to change the way you think about databases and Structured Query Language (SQL).[²](#footnotes.xhtml_fn_73) It’s key features are summarized on [https://www.sqlalchemy.org/features.html](https://www.sqlalchemy.org/features.html).

# Planning experiments and/or building on legacy data/information

Now that you’ve covered the technical or manual parts of setting up Python appropriately and interfacing with the most common data formats you might encounter in your scientific practice, it’s time to turn to science. The following concepts will cover

*   how to make existing experimental, i. e., data and information accessible to the programmatic/scripting approach described here by rearranging files according to a defined structure.

*   how design of experiments (DOE) tools for planning experiments can support the execution of the “right” experiments.

*   how already existing experiments can be used hand in hand with planned experiments according to the DOE approach. Here, it is crucial to understand that the support is mutual: When designing new experiments using a systematic approach you can take into account what has already been done experimentally and what does not work, i. e., which composition or parameter ranges to avoid. If you want to stick to the classical way of creating experiments, getting some inspiration from the systematic DOE-approach might lead to surprising formulations/compositions you hadn’t thought of before. Just give it a try.

# 25 Leveraging existing experiments

## Problem

You want to make data and information related to a particular project easily accessible for further processing.

## Context

Often during your academic or industrial career, you will become part of a project only after some data has been collected already. In an academic setting, you may be asked to continue the work of a former student who “has already done something in this direction”. Similarly, in the case of industrial research, you may be working on a particular spin-off project for which data exists from a parent project. More frequently, however, there are personnel changes at the project level, which may require you to quickly get an overview of past activities based on the available data.

## Solution

To date, most organizations still rely on an organized folder structure approach to handling data related to the experiments conducted. Within the example used throughout the remainder of this book, we want to take a closer look at a formulation consisting of three components, A, B and C. After mixing these components according to a defined protocol, the resulting material is subjected to different types of characterization. An overview of the experimental procedure is shown in [Figure 25.1](#9783111334578_006534.xhtml_b_9783111334608-030_fig_001).

![](graphic/converted/b_9783111334608-030_fig_001.jpg)

Figure 25.1 Formulation example considered throughout the following chapters. The formulations consist of the components A, B and C, and are characterized by several methods.

In order to programmatically check the completeness of the entire experimental set, it is beneficial – in the absence of a database solution acting as a single source of truth – to have same type of data sorted within individual folders. As shown in [Figure 25.2](#9783111334578_006534.xhtml_b_9783111334608-030_fig_002), the use of mono-fractional folders containing the respective results is recommended. In the example, there’s one for the experimental compositions and one for each characterization method.

![](graphic/converted/b_9783111334608-030_fig_002.jpg)

Figure 25.2 Folder structure for separate access to experimental data according to the different methods involved.

The following lines of code (see code section [25.1](#9783111334578_006534.xhtml_b_9783111334608-030_fig_003)) parse the available formulations from a Microsoft^® Excel^® file. The following steps check the availability of the corresponding experimental characterizations. Most importantly, the identification number of the formulations defined in the compositions file must to be picked up in the other characterization types to allow for a mapping.

![](graphic/converted/b_9783111334608-030_fig_003.jpg)

Listing 25.1  Reading experimental raw data from the above ordered folder structure.

As the overview variable shows, there’s calorimetry, Vicat and application data for each of the formulations, whose composition is specified in the *composition.xlsx* Microsoft^® Excel^® file.

## Discussion

Getting an overview of this kind of high-level quality is particularly relevant when you are getting started on new projects. In some cases, it may be necessary to reorder and rename the files to allow for an easy connection, i. e., and to define relationships between different types of experiments and compositions.

Keep in mind to involve your colleagues who may be working on the same project if applicable.

The way data is stored and how files are named can become a source of conflict as some people prefer “speaking names” even for the experimental results file. Instead of just using *P23_X_001* as the unique identifier, they might prefer something like *A52_B19_C29*. Be open to compromise here: A combined approach of using both the identifier for easy machine mapping *and* information for enhanced human accessibility might be a solution. The previous example could be coined as *P23_X_001__A52_B19_C29*.

## Further reading

For a more detailed discussion of the organized folder approach, see *Data Management for Natural Scientists*.[¹](#footnotes.xhtml_fn_74)

# 26 Planning experiments

## Problem

You want to plan a set of possibly few experiments to be performed, but at the same time ensure maximum information gain.

## Context

DOE is defined as a branch of applied statistics concerned with the planning, conducting, analysis, and interpretation of controlled tests to evaluate the factors that control the value of a parameter or group of parameters.[¹](#footnotes.xhtml_fn_75) From an intuitive point of view, the DOE approach is not natural to most people trained as natural scientists, who regularly prefer the use of “ladder studies”. This is evident when comparing DOE with the classical one-variable-at-a-time (OFAT) approach outlined in [Figure 26.1](#9783111334578_006685.xhtml_b_9783111334608-031_fig_001).

Taking the very basic example of varying only two parameters, let’s say the reaction time and reaction temperature of a chemical reaction, OFAT suggests keeping all but one parameter constant. In this scenario, any changes in the “results end”, e. g., experimental yield can be fully attributed to that one specific parameter that was changed. One the one hand, this has a positive aspect in terms of an exclusive attribution of *cause to effect*.[²](#footnotes.xhtml_fn_76) On the other hand, combined or interaction effects are systematically discarded in the OFAT-approach. But just because we do not look at them in the chosen set of experiments does not mean that they are not there.[³](#footnotes.xhtml_fn_77)

The DOE approach, however, aims to vary multiple parameters simultaneously according to a systematic pattern. This necessarily involves a sense of less control on the part of the researcher or technician carrying out the actual experiments. Interaction effects become more important than mono-causal relationships. But DOE also has some positive aspects:

![](graphic/converted/b_9783111334608-031_fig_001.jpg)

Figure 26.1 The OFAT and DOE approaches compared side by side.

*   Having to perform fewer experiments to gain a comparable amount of insight into a given system compared to the OFAT approach.

*   The ability to work with complex real-world formulations rather than simplified model systems, as you can easily vary five to eight parameters at a time.

*   Being able to make predictions of expected results based on the experimental evidence already collected.

## Solution

Use the dexpy package to design experiments using the DOE approach. In our example, we’d like to get proposed compositions for a ternary formulation consisting of components A, B and C. In these kind of mixtures, the relative contents of the components add up to 1, so essentially we are dealing with a two-parameter scenario here.[⁴](#footnotes.xhtml_fn_78) Since dexpy is not intentionally designed to handle such cases, some adaptions to the resulting pd.DataFrames are required. As shown in [Figure 26.1](#9783111334578_006685.xhtml_b_9783111334608-031_fig_002) we still receive a list of proposed experiments.

![](graphic/converted/b_9783111334608-031_fig_002.jpg)

Listing 26.1  Creating a set of proposed experiments for a ternary formulation using dexpy.

To visualize the ternary formulations created by dexpy, the mpltern-package is used to enable ternary projections of this kind of compositions.[⁵](#footnotes.xhtml_fn_79) In the scatter plot, each point represents a target experimental composition to be prepared and subsequently analyzed. The position within the triangle represents the composition in terms of the relative amounts of A, B and C.

![](graphic/converted/b_9783111334608-031_fig_003.jpg)

Listing 26.2  Visualization of the proposed experiments of a ternary formulation as obtained from dexpy.

The resulting visualization of the experiments to be performed after the processing outlined above is given in [Figure 26.2](#9783111334578_006685.xhtml_b_9783111334608-031_fig_004).

![](graphic/converted/b_9783111334608-031_fig_004.jpg)

Figure 26.2 Experiments suggested by the dexpy-package for a formulation consisting of components A, B and C taking into account user-defined boundaries displayed in a conventionally used ternary phase diagram.

A primer on ternary diagrams:

*   The tips of the triangles mark the pure compounds A, B and C.

*   On each baseline, the compound noted on the opposite tip is absent. On these baselines there is a gradual transition of the corresponding binary mixtures.

*   The closer a point is to a tip of the triangle, the higher is the content of that compound.

On the added *equal ratio A:C*-line, the ratio of A to C remains constant at 0.4:0.6, i. e., 2:3\. At the upper right side of the line, the mixture is binary, i. e., consisting of two components, while its pure compound B at the lower left end. In between, increasing amounts of component B are added to the initial binary A:C.

## Discussion

DOE is certainly an approach to (industrial) science that takes some getting used to. Depending on the field you are working in, it’s either more or less important to conduct as few experiments as possible to ensure maximum information gain. In a production-type setting, where one experiment means occupying, say, six people’s time for a day and producing 10 tons of non-marketable product, you would definitely think a bit more about the necessity than you would in a conventional R&D-type setting, where producing one more formulation might take 15 minutes of one person’s time and a negligible amount of additional raw material cost.

In this sense, as R&D scientists, we are in a comfortable position to use DOE as an additional source of inspiration or list of suggestions for the set of experiments to be conducted. You’ll also be able to discard certain suggested experiments, thereby sacrificing some predictive power of the resulting model, but also to add other experiments not foreseen by your DOE-tool of choice. After all, the subsequent analysis will benefit from the additional data points. This is especially true for replicating experiments in order to get an estimate of repeatability.

## Further reading

5 Further Python-packages supporting DOE are DoEgen[⁶](#footnotes.xhtml_fn_80) and doepy.[⁷](#footnotes.xhtml_fn_81)

There are also a number of commercial software solutions that use the DOE approach available. Among the most popular in industrial research are JMP[⁸](#footnotes.xhtml_fn_82) and MODDE.[⁹](#footnotes.xhtml_fn_83) The strength of these software packages is certainly that they allow much more fine-tuning in a highly user-friendly way via sophisticated Graphical User Interfaces (GUIs).

A detailed overview of the tools required for optimal experimental design and analysis is given in the *Handbook of Design and Analysis of Experiments*.[^(10)](#footnotes.xhtml_fn_84)

# 27 Using legacy and planned experiments hand in hand

## Problem

You want to gain additional insight based on (or “on top of”) already existing characterization results.

## Context

Continuing on the case outlined in Concept [26](#9783111334578_006685.xhtml_b_9783111334608-031), where formulation compositions for ternary mixtures consisting of components A, B and C were obtained using the dexpy-package, the following situation might arise: Let’s assume, one of the previously created mixtures was identified as meeting a first set of “technical” criteria. After some test runs with potential customers, it’s discovered that further modifications are needed to meet certain – previously unknown – constraints in terms of color and storage stability. Based on existing expertise, a colleague decides to add two more compounds, X and Y, in small amounts to counteract these undesired effects, adding an additional layer of complexity. In essence, the former ternary formulation becomes a mixture of five components, as outlined in [Figure 27.1](#9783111334578_006947.xhtml_b_9783111334608-032_fig_001).

![](graphic/converted/b_9783111334608-032_fig_001.jpg)

Figure 27.1 Conceptual sketch of the creation of new formulations based on existing compositions for which some experimental data are available.

But does this mean that the previous experiments on the ternary system have no value for the updated question? Of course not. The ternary mixtures can be considered as the “trivial cases” of five-component mixtures, where the relative content of components X and Y is set to zero. From this perspective, we have been collecting experiments for the five-component formulations all along. The challenge is to translate this understanding into the following lines of code.

## Solution

The key to understanding the five-component system based on the experiments already conducted for the ternary mixtures is based on

*   “rewriting” the legacy experiments in terms of the new “broader” experiments.

*   generating a new set of suggested experiments via a DOE package. Again, we use dexpy (as introduced in Concept [26](#9783111334578_006685.xhtml_b_9783111334608-031)).

*   sorting out suggested experiments that are considered irrelevant or duplicates of the existing experiment based on a similarity criterion.

The suggested procedures are shown in code section [27.1](#9783111334578_006947.xhtml_b_9783111334608-032_fig_002). An important step is to determine how “different” two experiments are from each other in terms of their composition. This is where *distance metrics* comes in. This term refers to functions that determine a value to describe the pairwise difference between observations in an *n*-dimensional space as a non-negative real number. In simpler terms, it allows us to answer questions of the type: *How different is formulation number 4 from formulation number 8 expressed as a single number? Is this difference greater or smaller than for formulations number 5 and 16?*

![](graphic/converted/b_9783111334608-032_fig_002.jpg)

Listing 27.1  Upgrading legacy three-component formulations to five-component formulations via dexpy.

Take a look at the dist_matrix variable and compare the differences between the initial ternary formulations and the top five component formulations built on it.[¹](#footnotes.xhtml_fn_85)

## Discussion

The “mixture of mixtures” scenario described here is quite common in an industrial research type setting. Many times, formulation competence, i. e., which and how these components are mixed, is the key to success and failure of entire companies.[²](#footnotes.xhtml_fn_86)

This kind of game can obviously also be played the other way around. A formulation project could start with mixing, e. g., a solvent, an antioxidant, and ten different types of hardeners as a screening study. To allow for a simplistic manufacturing, a process requirement might be to limit the number of hardeners used in a formulation to a certain threshold. Assuming that the composition of the screened hardener components is available to you (to a “sufficiently precise level”; this is where domain and expert knowledge comes into play) either from product information or analyses, the experiments conducted could be rewritten: In this scenario, the number of compounds within the final formulations can be reduced assuming that the screened hardeners consist themselves of the same components in varying relative proportions. In this scenario, going one level “deeper”, helped to reduce the apparent complexity of the set of experiments. In a sense, it is the task of a scientist to find a representation of experiments that is as simple as possible so that maximum insight can be extracted.

## Further reading

In addition to building experimental designs with numerical options, the dexpy package also allows you to take into account categorical data.[³](#footnotes.xhtml_fn_87)

# Collecting experimental data / lab work phase

Slowly but steadily we are approaching the realm of “real” hands-on lab work. Aside from the preparative aspects, we want to focus on more data-intense tasks associated with many characterization methods such as spectroscopy, thermal analysis, and wet chemical analysis, to name only a few. Ultimately, you’ll end up with either an individual results file or an entry into a database system. This may be facilitated by the software provided by the equipment manufacturer, a solution provided by your research institute or company, or a licensed third-party solution. Either way, in order to bring in your domain and expert knowledge on the actually obtained experimental data, you need to be able to “work” with it.

The ability to simply use already existing solutions, i. e., Python packages to handle dedicated tasks is certainly the more convenient situation (see Concept [28](#9783111334578_007133.xhtml_b_9783111334608-034)).

If you are not aware of an existing solution and cannot find a suitable one on either the public or private package indices available to you, you have no choice but to build the solution you need to perform your desired workflow in an efficient and – most importantly – reproducible manner (see Concept [29](#9783111334578_007343.xhtml_b_9783111334608-035)).

Both scenarios are described below.

# 28 Using dedicated modules – use what’s available

## Problem

You have collected a set of filed-based experimental raw data from a particular type of analytic instrument and have a specific type of analysis in mind. The software package provided by the manufacturer does not allow for scientific analysis of the generated results but is designed only to control machine settings and experimental procedures.

## Context

Much to the surprise and astonishment of numerous scientists and analyticas practitioners, the standard software that comes with analytical instruments regularly does not allow for the extraction of user-specified characteristics from “typical” results. Of course, the aforementioned typical shape may vary more or less strongly depending on the application for which a vendor sells its instrument. Nevertheless, this remains a source of considerable workarounds and manual effort on many sides. Even when a certain type of analysis is provided by the software and intended by the manufacturer, the possibility to compare these parameters across a set of experiments (such as the set of formulations created in Concept [26](#9783111334578_006685.xhtml_b_9783111334608-031)) in a reasonable, user-friendly, and appealing way is all too often not available out of the box.

To overcome this lack of analysis and visualization capabilities, most researchers rely on a combination of considerable manual effort and more or less developed Microsoft^® Excel^® skills.

## Solution

Navigate to [https://pypi.org/](https://pypi.org/) and try to identify a package that meets your requirements based on the respective descriptions and the keywords provided. Assuming we have collected experimental heat flow calorimetry results,[¹](#footnotes.xhtml_fn_88) appropriate search terms to provide might be the name of the method and the manufacturer of the device. A screenshot of the The Python Package Index (PyPI)’s landing page is given in [Figure 28.1](#9783111334578_007133.xhtml_b_9783111334608-034_fig_001).

![](graphic/converted/b_9783111334608-034_fig_001.jpg)

Figure 28.1 Screenshot of PyPI’s landing page.

When you run the search, you’ll be provided with a list of packages sorted by relevance, as the engine assumes. Be prepared to *not* find the solution you’ll end up working with as the top results (see [Figure 28.2](#9783111334578_007133.xhtml_b_9783111334608-034_fig_002)).

![](graphic/converted/b_9783111334608-034_fig_002.jpg)

Figure 28.2 Keyword search on PyPI.

Depending on how well the package matches the keywords you are looking for, it will appear higher or lower in the list. Also, consider installing multiple packages aiming to solve the task you have in mind, and follow the – hopefully provided – examples that come with the package of your choice. In this example, we’ll continue with the tainstcalorimetry package, whose landing page is shown in [Figure 28.3](#9783111334578_007133.xhtml_b_9783111334608-034_fig_003).

![](graphic/converted/b_9783111334608-034_fig_003.jpg)

Figure 28.3 Homepage of the tainstcalorimetry package on PyPI.

Following the example usage suggested there, the first step is to define the local path to the experimental raw data. After the results have been parsed, they are available for further plotting and analysis tasks as outlined in code section [28.1](#9783111334578_007133.xhtml_b_9783111334608-034_fig_004).

![](graphic/converted/b_9783111334608-034_fig_004.jpg)

Listing 28.1  Using tainstcalorimetry for basic plotting and analysis.

Basic plotting allows you to compare the collected experimental data in just a few lines of code. The same is true for the evaluation of peak positions. Most of the code above is actually dedicated to specifying the plots according to the idea in mind: side-by-side comparison of the samples with an indication of the identified peak positions (see [Figure 28.4](#9783111334578_007133.xhtml_b_9783111334608-034_fig_005)).

![](graphic/converted/b_9783111334608-034_fig_005.jpg)

Figure 28.4 Representation of experimental *data* and extracted peak position *information* based on the tainstcalorimetry package.

## Discussion

Since these “helper” packages are – at the time of writing – provided by researchers rather than the actual instrument manufacturers, it is quite common for multiple packages to be available on PyPI for the same analytical instrument. Therefore, it may take some effort on your part to identify the one that suits your needs best. Also, don’t be afraid to contact the maintainers listed on the projects landing pages on PyPI directly (unless they explicitly write on the project pages that they do not wish to be contacted). Many of them will be happy about further input and will appreciate the support of additional contributors.

## Further reading

Available packages related to common analysis devices include:

*   aprheology[²](#footnotes.xhtml_fn_89) allows processing of experimental results from Anton Paar rheometers.[³](#footnotes.xhtml_fn_90)

*   bruker-utils[⁴](#footnotes.xhtml_fn_91) is a module of functions for easy handling of Bruker NMR data in Python.

*   tainstcalorimetry[⁵](#footnotes.xhtml_fn_92) allows interfacing with experimental results file from TAM Air calorimeters.

# 29 Using dedicated modules – build what’s missing

## Problem

You have collected a set of file-based experimental raw data from a particular type of analytical device and have a certain type of analysis in mind. The software package provided by the vendor does not allow scientific analysis of the generated results *and* (as opposed to Concept [28](#9783111334578_007133.xhtml_b_9783111334608-034)) you cannot find a Python package that provides a sufficient level of convenience for handling everyday tasks related to this type of experimental raw data.

## Context

Much to the surprise and astonishment of numerous scientists and practitioners of analytical tasks, the standard software that comes with analytical equipment regularly does not allow the extraction of user-specified characteristics from “typical” results. Of course, the aforementioned typical shape may vary more or less strongly depending on the application for which a vendor sells its instrument. Nevertheless, this remains a source of considerable workarounds and manual effort on many sides. Even when a certain type of analysis is provided for by the software and intended by the manufacturer, the ability to compare these parameters across a set of experiments (such as the set of formulations created in Concept [26](#9783111334578_006685.xhtml_b_9783111334608-031)) in a reasonable user-friendly, and appealing way is all too often not achievable out of the box.

To overcome this lack of analysis and visualization capabilities, most researchers rely on a combination of manual effort and more or less developed Microsoft^® Excel^® skills.

## Solution

Combine the capabilities coming with already existing Python packages for your specific purposes to achieve your desired “what you get is what you mean” capabilities. In terms of natural scientific data, these tasks can often be reduced to the following steps:

*   extracting tabular experimental data to a pd.DataFrame

*   extracting, i. e., picking characteristic values from this pd.DataFrame and/or

*   extracting further parameters from the pd.DataFrame that are not accessible from it alone, but rely on more dedicated analysis using, e. g., the scipy and/or lmfit packages.

The code section [29.1](#9783111334578_007343.xhtml_b_9783111334608-035_fig_001) introduces scripts for the tasks of “getting data” and “getting peaks” based on artificially created result files.

![](graphic/converted/b_9783111334608-035_fig_001.jpg)

Listing 29.1  Building a script as a first step towards the get_data function.

The next step according to code section [29.2](#9783111334578_007343.xhtml_b_9783111334608-035_fig_002) is defining the get_data and the get_peaks functions.

![](graphic/converted/b_9783111334608-035_fig_002.jpg)

Listing 29.2  Defining the get_data and the get_peaks functions.

To conclude, the defined functions are used in code section [29.3](#9783111334578_007343.xhtml_b_9783111334608-035_fig_003).

![](graphic/converted/b_9783111334608-035_fig_003.jpg)

Listing 29.3  Using the get_data and the get_peaks functions defined above.

## Discussion

If you take the effort of creating utilities such as the get_data and the get_peaks functions defined above, sharing them within your (trusted) network is highly appreciated (see Concept [45](#9783111334578_010704.xhtml_b_9783111334608-054)).

To test the functionality of your functions, it is recommended to transfer them to a new module, i. e., file and install it locally. Therefore,

*   initialize the new package using poetry poetry new,

*   copy the former scripts and transfer them to one or several modules within the package,

*   install the package locally pip install -e . and

*   optionally, build the package locally for sharing with poetry build.

## Further reading

Based on this idea, packages referenced in Concept [28](#9783111334578_007133.xhtml_b_9783111334608-034) have been created.

# Visualization of experimental results

In order to provide both *data* and *information* for introducing the various plotting options, the following scripts (code section [29.1](#chapter-006.xhtml_b_9783111334608-036_fig_001) and code section [29.2](#chapter-006.xhtml_b_9783111334608-036_fig_002), respectively) have been compiled. They are used to collect *clean* data into Microsoft^® Excel^® files for easy plotting.

![](graphic/converted/b_9783111334608-036_fig_001.jpg)

Listing 29.1  Collecting experimental *data* across multiple source files for further processing and visualization.

![](graphic/converted/b_9783111334608-036_fig_002.jpg)

Listing 29.2  Collecting *information* across multiple source files for further processing and visualization.

# 30 Simplicity of matplotlib

## Problem

You want a simple representation of experimental data and information that allows a high degree of customization.

## Context

Visualizing experimental results in a “meaningful” way is probably one of *the* tasks of a natural scientist, as a compelling set of visuals serves as a way to effectively communicate your findings. The highest standards are probably set by scientific journals, where only thoroughly validated and peer-reviewed research should be made available to a wider audience.

But is this actually the main part of scientific work? Most of the visualization and plotting is done “on the fly” immediately after an experiment is conducted to get an impression of the validity of a measurement. Did everything go as planned? Was there a problem with the machine? Were the correct settings used? These are the first questions that are regularly asked when new experimental results are received.

Once these criteria have been met, a typical next step is to compare multiple experiments. How does sample A compare to sample B? Is there a trend in the series transitioning from samples A through D? Why is there a deviation from the pattern in sample C?

You’d like to be able to perform these routine plotting tasks efficiently and with high quality without having to copy data from one file to another in order to compare results and visualize them according to your specific preferences.

## Solution

Use properly sorted data and the matplotlib package to visualize your results as shown in code section [30.1](#9783111334578_007624.xhtml_b_9783111334608-037_fig_001). The basic function of matplotlib is plot. It takes the data points to plot and numerous additional keywords that allow for customization. Here we will go through all the samples, select a few of them, and customize the plots according to their identity.

![](graphic/converted/b_9783111334608-037_fig_001.jpg)

Listing 30.1  Using matplotlib for custom visualizations.

The resulting plots can also be saved in various formats for documentation and/or publication (see [Figure 30.1](#9783111334578_007624.xhtml_b_9783111334608-037_fig_002)).

![](graphic/converted/b_9783111334608-037_fig_002.jpg)

Figure 30.1 Side-by-side comparison of experimental heat flow calorimetry results including a visually distinct (dashed) guide-to-eye line.

The benefit of strong customization options comes at the cost of (some) verbosity compared to other plotting libraries.

## Discussion

The flexibility and large number of options of matplotlib comes at the cost of complexity. Compared to other plotting libraries (see Concept [32](#9783111334578_007988.xhtml_b_9783111334608-039) and Concept [33](#9783111334578_008143.xhtml_b_9783111334608-040)), many lines of code are needed to achieve a *a* visualization. From another perspective, you need this number of lines of code to get *the* visualization you have in mind as matplotlib is highly precise and customizable. As a natural scientist, I think it’s well worth the effort lo learn it, as it allows you to generate both on-the-fly plots and publication-quality figures.

## Further reading

For an overview of the possibilities that come with matplotlib, see their *gallery*,[¹](#footnotes.xhtml_fn_93) which is a valuable resource.

# 31 Creating a custom matplotlib style

## Problem

You would like to have all your matplotlib plots (and built on top of the plotting libraries) styled according to defined guidelines.

## Context

As outlined in Concept [30](#9783111334578_007624.xhtml_b_9783111334608-037), matplotlib provides enormous flexibility at the cost of some verbosity. Maintaining “proper”, i. e., consistent formatting of plots over a longer period of time is a challenge in itself if you do not have proper helpers.

This may not seem decisive at first, but keep in mind that these kinds of visual distractions add up. In the end, it might be much more difficult to identify crucial experimental effects if you get lost in sorting out the visual clutter.

## Solution

To save you time configuring, e. g., the location of labels, default fonts and sizes, to name just a few, there’s also the option of adding a custom matplotlib style file of the type *mplstyle*. Within this file, any of the parameters defined in the online template file can be configured.[¹](#footnotes.xhtml_fn_94) An example of such a file is given in code section [31.1](#9783111334578_007770.xhtml_b_9783111334608-038_fig_001).

![](graphic/converted/b_9783111334608-038_fig_001.jpg)

Listing 31.1  Example of a *mplstyle* file for configuring the appearance of matplotlib visualizations.

To make the new style called *p23* available in our plots, we need to move it to the matplotlib’s configuration directory and reload the style library. Once available, we can check the newly available style as described in code section [31.2](#9783111334578_007770.xhtml_b_9783111334608-038_fig_002).

![](graphic/converted/b_9783111334608-038_fig_002.jpg)

Listing 31.2  Using matplotlib for custom visualizations.

Using or rather applying the newly available style *p23* is as easy as setting the matplotlib style according to code section [31.3](#9783111334578_007770.xhtml_b_9783111334608-038_fig_003).

![](graphic/converted/b_9783111334608-038_fig_003.jpg)

Listing 31.3  Using matplotlib for custom visualizations.

Except for the style selection and the initial effort of adding the *p23* style to the matplotlib’s style library, the script is unchanged compared to Concept [30](#9783111334578_007624.xhtml_b_9783111334608-037). The resulting plot is shown in [Figure 31.1](#9783111334578_007770.xhtml_b_9783111334608-038_fig_004).

![](graphic/converted/b_9783111334608-038_fig_004.jpg)

Figure 31.1 Overview of heat flow calorimetry curves using the custom *p23* matplotlib style.

## Discussion

Configuring the appearance of plots using matplotlib styles is a convenient way of maintaining consistency within a project. Note that several available styles can be provided to the matplotlib.style.use function as a Python list. As a result, the keywords specified for one style are overwritten by the keywords specified for the next style. Therefore, changing the order of styles declared in the function may affect the final appearance of the plot in certain aspects.

Try adding the *bmh* style as an additional source of formatting defaults. Change the order of the styles provided and check the available options via the matplotlib.style.available attribute.

## Further reading

An overview of the options available with matplotlib is given in its *gallery*,[²](#footnotes.xhtml_fn_95) which is a valuable resource.

The SciencePlots-package[³](#footnotes.xhtml_fn_96) configures matplotlib to generate plots according to the requirements of major scientific journals.

# 32 Convenience of seaborn

## Problem

You want a quick representation of experimental data and information and are willing to sacrifice some options for customization.

## Context

Often, a comparison of experimental data is required as a first step for further evaluation. Therefore, you might want to compare the most recent set of experimental data with all data originating from the same type of experimental procedure, or you may want to limit the comparison to a selection. In either of these scenarios, the ability to perform basic plotting tasks will save you a considerable amount of time.

## Solution

Use properly sorted data and seaborn to visualize your results, as shown in code section [32.1](#9783111334578_007988.xhtml_b_9783111334608-039_fig_001). The seaborn package works best, i. e., according to the expectations and needs of us natural scientists, when relying on the *long-data format*.[¹](#footnotes.xhtml_fn_97) In this file, all tabular data is formatted to contain all numeric values in one column and one or more columns representing the context of the values. In our example, the normalized heat flow data column represents the value column, and the experiment column defines the context of those values.

![](graphic/converted/b_9783111334608-039_fig_001.jpg)

Listing 32.1  Using the seaborn package for visualizations.

The resulting plot is shown in [Figure 32.1](#9783111334578_007988.xhtml_b_9783111334608-039_fig_002).

![](graphic/converted/b_9783111334608-039_fig_002.jpg)

Figure 32.1 Visualization of heat flow calorimetry curves using the seaborn package.

## Discussion

The numerous out-of-the-box features of seaborn come at the cost of a reduced customization experience. However, compared to other plotting libraries (see Concept [30](#9783111334578_007624.xhtml_b_9783111334608-037) and Concept [33](#9783111334578_008143.xhtml_b_9783111334608-040)), only a few lines of code are needed to achieve an impressive visualization. This is true if the data to be displayed is structured in the required “long” format and your target plot is close to the built-in available plot types. To account for the lack of customization experienced, seaborn plots can be further modified using matplotlib.

Also, the previously defined matplotlib style can be used to customize the appearance of seaborn plots.

## Further reading

For an overview of the possibilities that come with seaborn, see its *gallery*,[²](#footnotes.xhtml_fn_98) which is a valuable resource.

# 33 Interactivity of plotly

## Problem

You want to have an interactive and fast representation of experimental data and information and are willing to sacrifice some options for customization.

## Context

Often, a comparison of experimental data is required as a first step towards further evaluation. For example, you may want to compare the most recent set of experimental obtained with all the data from the same type of experimental procedure, or you may want to limit the comparison to a selection. In either of these scenarios, the ability to perform basic plotting tasks will save you a considerable amount of time.

## Solution

Use properly sorted data and the plotly-package[¹](#footnotes.xhtml_fn_99) to interactively visualize your results as shown in code section [33.1](#9783111334578_008143.xhtml_b_9783111334608-040_fig_001).

![](graphic/converted/b_9783111334608-040_fig_001.jpg)

Listing 33.1  Using plotly for visualizations.

The real benefit of working with plotly or its lower-level interface plotly-express is the ability to create interactive plots in only a few lines of code. To maintain the interactivity suggested in [Figure 33.1](#9783111334578_008143.xhtml_b_9783111334608-040_fig_002), where the individual viewer can define which experiments and which areas are examined, a plotly figure can be exported to hypertext markup language (HTML) format, which can be opened by browser applications such as Google Chrome, Microsoft Edge, and the like. In the example, deselected experiments are displayed in the legend by a grayed out appearance. In addition, hovering the mouse pointer over the individual plot lines will highlight the characteristics of the corresponding data point in an info box. There are numerous options for configuring both the level of interactivity and the information displayed as hover texts.

![](graphic/converted/b_9783111334608-040_fig_002.jpg)

Figure 33.1 Interactive image export of a plotly figure as a HTML-file. Hovering over the lines provides additional information about the measured point. Clicking on the legend entries on the right-hand side allows you to show or hide curves related to an individual sample.

Additionally, seaborn allows you to save the plots as static images, as shown in [Figure 33.2](#9783111334578_008143.xhtml_b_9783111334608-040_fig_003).

![](graphic/converted/b_9783111334608-040_fig_003.jpg)

Figure 33.2 Static image export of a plotly figure.

## Discussion

The numerous out-of-the-box features of plotly come at the cost of a reduced customization experience. However, compared to other plotting libraries (see Concept [30](#9783111334578_007624.xhtml_b_9783111334608-037) and Concept [32](#9783111334578_007988.xhtml_b_9783111334608-039)), only a few lines of code are needed to achieve an impressive interactive visualization. This holds true if the data you want to display is structured in the required format and your target plot is close to the built-in available plot types.

## Further reading

For an overview of the options available with plotly, see its *gallery*,[²](#footnotes.xhtml_fn_100) which is a valuable resource.

# 34 Representing multidimensional data

## Problem

You want to visually represent multidimensional experimental data.

## Context

Presenting multidimensional data in a way that is easy to understand is one of the key challenges in the field of formulation chemistry. At one end of the data to be displayed is the chosen composition of a certain mixture. In the present example, this mixture is characterized according to a certain set of methods (in our case, a viscosity, a maximum pull-off force and the heat flow calorimetry characteristics of the peak position and the corresponding normalized heat flow are determined) as shown in [Figure 34.1](#9783111334578_008296.xhtml_b_9783111334608-041_fig_001).

![](graphic/converted/b_9783111334608-041_fig_001.jpg)

Figure 34.1 Characteristics of an individual formulation. Compositions can be represented in terms of relative content. Measured properties/characteristics are assigned to these specific components A, B and C.

Here, for the sake of argument, we have three initially determined values (also referred to as inputs) and four measured or resulting parameters (also referred to as outputs). In a more realistic setting, the number of independently defined inputs and resulting outputs may be much larger. In addition to these numerically available numbers, you may have certain hypotheses about *cause and effect* in mind. For example, the ratio of two components might be correlated with an experimentally determined characteristic.

## Solution

A convenient way to visualize multidimensional data is provided by the plotly-package’s[¹](#footnotes.xhtml_fn_101) parallel_coordinates function to interactively (if saved as HTML) visualize your results as shown in [34.1](#9783111334578_008296.xhtml_b_9783111334608-041_fig_002). Derived characteristics, such as concentration ratios of the components, can be added as additional columns to the pd.DataFrame.

![](graphic/converted/b_9783111334608-041_fig_002.jpg)

Listing 34.1  Visualizing multidimensional data using parallel_coordinates.

In the resulting parallel coordinates plot shown in [Figure 34.2](#9783111334578_008296.xhtml_b_9783111334608-041_fig_003), the numerical values are displayed vertically in one column each. Results corresponding to one *observation*, i. e., one row in the data table, i. e., pd.DataFrame are represented by an individual line. The number of rows is equal to the number of experiments considered. Using the parallel coordinates plot, it seems possible to summarize the key findings of an entire formulation project (with limited scope, of course). In this plot, “parallel, i. e.,non-intersecting” lines between neighboring colors indicate a high correlation coefficient. Conversely, “crossing” lines indicate a negative correlation.

![](graphic/converted/b_9783111334608-041_fig_003.jpg)

Figure 34.2 Display of multidimensional data related to the compositions and experimental properties of the formulations studied using the plotly’s parallel_coordinates function.

These correlations can also be verified using a conventional correlation matrix as accessible from seaborn’s heatmap function. To familiarize yourself with the presentation of high and low correlation coefficient values, the low correlation value between the variables A and B:C is shown next to the high correlation value between the variables B:C and B in [Figure 34.3](#9783111334578_008296.xhtml_b_9783111334608-041_fig_004) in the parallel coordinates plot and in [Figure 34.4](#9783111334578_008296.xhtml_b_9783111334608-041_fig_005) in the correlation heatmap for comparison.

![](graphic/converted/b_9783111334608-041_fig_004.jpg)

Figure 34.3 Same as [Figure 34.2](#9783111334578_008296.xhtml_b_9783111334608-041_fig_003) but with dimensions rearranged for highlighting correlations.

![](graphic/converted/b_9783111334608-041_fig_005.jpg)

Figure 34.4 Heatmap of correlation coefficients within the example dataset representing the relationships between the ternary formulation consisting of components A, B and C, and the measured experimental characteristics.

## Discussion

Once again, the interactivity of plotly plots shines in the parallel coordinate representation of multidimensional data. It allows a true “hands-on” experience for understanding your project data. Key features include

*   selecting a certain range of values for one or more target characteristics in the sense of a “target corridor” by left-clicking the mouse. Only observations, i. e., experiments falling within this range will be highlighted, while the remaining experiments will be grayed out (see [Figure 34.3](#9783111334578_008296.xhtml_b_9783111334608-041_fig_004)).

*   shifting the above mentioned target ranges up and down along one of the axes. This allows answering questions of the following type:

    *   How does a particular output characteristic change when the concentration of a certain input is increased (or decreased)?

    *   If a particular output characteristic is to be modified in a certain direction, how must the inputs be changed?

*   shifting, i. e., rearranging column orders by dragging and dropping to reveal either a positive correlation (parallel lines) or an anticorrelation (crossing lines).

## Further reading

For an overview of other options available with plotly, see the project’s *gallery*.[²](#footnotes.xhtml_fn_102)

# 35 Representing multidimensional data in a funny way

## Problem

You want to visually represent multidimensional experimental data in a way that is understandable, preferably to a non-expert audience.

## Context

Presenting multidimensional data in an easily understandable way to an audience unfamiliar with the details of your data, e. g., in the context of a broader conference talk is one of the key challenges in the field of scientific data presentation. The high dimensionality of the data presented is also likely to cause a loss of your audience’s attention. Since oversimplifying, i. e., reducing the dimensionality may not be feasible or your preferred solution, the use of a *Chernoff* face type representation may be worth a try.

## Solution

Use the ChernoffFace package[¹](#footnotes.xhtml_fn_103) to generate Chernoff face type diagrams. The key idea here is to display multivariate data in the form of a human-like cartoon face. Individual features such as eyes, ears, mouth, and nose represent values of the variables by their shape, size, placement, and orientation. The idea behind using faces is that humans can easily recognize faces and notice small changes.

All that remains to be done is to scale your experimental data properly so that it can be displayed using the Chernoff faces as shown in code section [35.1](#9783111334578_008518.xhtml_b_9783111334608-042_fig_001).

![](graphic/converted/b_9783111334608-042_fig_001.jpg)

Listing 35.1  Using the ChernoffFace package to visualize multidimensional data.

To get an idea of the implications of the numerical values, the faces of the parameters *FaceSize*, *EyeSize*, *MouthWidth* and *MouthSmile* for values of 0.2, 0.5 and 0.8 are shown in [Figure 35.1](#9783111334578_008518.xhtml_b_9783111334608-042_fig_002).

![](graphic/converted/b_9783111334608-042_fig_002.jpg)

Figure 35.1 Increasing the *FaceSize*, *EyeSize*, *MouthWidth* and *MouthSmile* properties of *Chernoff* faces in three steps of 0.2, 0.5 and 0.8.

Similarly, more or less similar formulations, i. e., compositions of ternary compounds consisting of A, B and C can be readily visually identified from the [Figure 35.2](#9783111334578_008518.xhtml_b_9783111334608-042_fig_003).

![](graphic/converted/b_9783111334608-042_fig_003.jpg)

Figure 35.2 Presentation of the experimental properties of the studied formulations represented by the ChernoffFace package.

Get the numeric values represented in [Figure 35.2](#9783111334578_008518.xhtml_b_9783111334608-042_fig_003) from the above code section [35.1](#9783111334578_008518.xhtml_b_9783111334608-042_fig_001) and confirm the “visually experienced similarity” also in the underlying pd.DataFrame.

## Discussion

At the time of writing, the use of Chernoff faces to represent multidimensional data is not a standard in the natural sciences, in particular chemistry and materials science. However, due to the advantages described above, it is expected that they could be a valuable technique, especially in the context of conveying complex experimental results within a short time frame to an audience (also referred to as *Storytelling with data*[²](#footnotes.xhtml_fn_104)) not familiar with “your” topic in full detail.

## Further reading

Several applications of the method of graphical representation of multivariate data via Chernoff faces are described in scientific literature.[³](#footnotes.xhtml_fn_105)

# Approaching the scientific questions (modeling and recommendation)

So far, we have dealt mostly with “organizational” issues and laying the foundations for gaining value from thoroughly planned, executed, and analyzed experiments. The following concepts will foucus on modeling aspects. The goal of these models is to enable you to make informed predictions about the (most likely) expected behavior of your system, taking into account *all* experimental evidence.

To be very clear, the predictions, i. e., expected values are not “out of the blue”, but based on *your* experimental data and the results of your analysis as indicated in [Figure 5](#chapter-007.xhtml_b_9783111334608-043_fig_001). This also emphasizes the importance of running experiments thoughtfully and accurately – every single experimental data point matters!

![](graphic/converted/b_9783111334608-043_fig_001.jpg)

Figure 5 From individual experiments to a continuous model.

On the other hand, since potentially the entire set of experimental results is considered in the modeling, the tendency to over-interpret results related to one experimental composition can be reduced. If only one of the results does not quite “fit in”, it is recommended to repeat the experiment.

# 36 Picking relevant data and information

## Problem

To prepare for the modeling steps introduced in the following, you want to combine all input and output information into a single table.

## Context

To build a model of your studied system, you need to have “all” information at your fingertips in order to mathematically describe the relationships between *inputs* and *outputs*. In other words: You would like to understand how your system responds, i. e., the output when you change the composition, i. e., the input.

At some point, you’re going to have to draw a line in the sand. What do you consider “relevant” in this context, given your domain knowledge and experience in this area? There are also commercial aspects and business decisions to consider, at least if you are active in industrial research. Whatever the inputs and outputs, it is recommended to work your way from simpler to more complex models.

On the input side, we want to focus on the composition in terms of the relative contents of A, B and C first. If this does not explain the observed effects, the inputs could be extended to include characteristics of the mixing procedure or other processing parameters introduced during formulation development. If this still does not explain the observed effects, the inputs could be extended to include the batches and the corresponding ages of the components A, B and C.

On the output side, it is good practice to limit the output to characteristics that are relevant to specific scientific or business related objectives. For example, you may want to exceed a certain material pull-off strength value to label your adhesive as “extra strong”. At the same time, it should be as inexpensive as possible and allow for a certain processing time. The processing time requirement can be translated – in terms of measurement – into a minimum value of Vicat time and peak position derived from heat flow calorimetry.

## Solution

In our showcase example, the combination of the prepared inputs and outputs is achieved using the pandas package as shown in code section [36.1](#9783111334578_008728.xhtml_b_9783111334608-044_fig_001). With these in hand, creating visualizations is a straightforward task (see Concept [30](#9783111334578_007624.xhtml_b_9783111334608-037), Concept [32](#9783111334578_007988.xhtml_b_9783111334608-039) and Concept [33](#9783111334578_008143.xhtml_b_9783111334608-040)).

![](graphic/converted/b_9783111334608-044_fig_001.jpg)

Listing 36.1  Picking relevant *data* and *information* using pandas.

An alternative to manually assembling inputs and outputs using the above procedure is to store both inputs and outputs in a dedicated Relational Database Management System (RDBMS) or other solutions tailored to your needs.

## Discussion

It is critical to recognize, that requirements may change during the life of the project. To stick with the example above, a rather vague requirement such as “workability” might have to be increased above the level initially assumed based on feedback received during the project. In terms of calorimetry and vicat characteristics, this would result in higher values for both properties.

Also, having both inputs and outputs together allows for an easy monitoring or project progress as indicated in [Figure 36.1](#9783111334578_008728.xhtml_b_9783111334608-044_fig_002). All too often, most new insight is gained from an initial set (here “Set 1”) of experiments. Follow-up and additional experiments may confirm the findings from the initial experiments and occasionally extend the accessible output ranges up and down to some extent.

![](graphic/converted/b_9783111334608-044_fig_002.jpg)

Figure 36.1 Experimental characteristics of a project summarized. The “Sets” referenced therein refer to groups of experiments run at different stages of a project, such as “identifying trends / screening”, “restricting to focus area” and “fine-tuning”.

If you are experiencing this “measuring within known limits” scenario, it is time to reconsider your entire experimental setup. Among the questions you might want to ask yourself are the following:

*   Does the formulation have to be extended to include another component D to move into a new output range?

*   Is the available experimental equipment precise enough to resolve the changes introduced by the variation of inputs?

## Further reading

Typically, not all the features present in your dataset are important to get the best model performance. In addition to relying on domain and expert knowledge about which characteristics are relevant in a given dataset, there are the more systematic approaches of *feature selection*[¹](#footnotes.xhtml_fn_106) and *feature engineering*.[²](#footnotes.xhtml_fn_107)

The systematic, however, generally works best for larger datasets. In the natural sciences, we are all too often *not* in the convenient position of having hundreds, thousands or even more observations, i. e., experiments available. In most cases, we have to settle for much less, as creating additional observations means using expensive materials and labor in the lab. Therefore, a combined approach of both domain knowledge and systematic methods is proposed.

# 37 Building a model with gplearn

## Problem

You want to build a model “connecting” the inputs and – considered relevant – outputs based on experimental data to improve your understanding of the system being analyzed.

## Context

Let’s assume, we’ve run a decent number of experiments, i. e., varied the relative contents on the *input* end of our exemplary formulation and collected all the – considered – relevant characteristics on the *output* end of things. At this point, it is time to establish the “relation” between inputs and outputs. In natural scientific terms, this is also associated with expressions such as

*   determining structure-property relationships,

*   mapping cause to effect,

*   finding out the *Why*

and others. The traditional way of establishing this connection between inputs and outputs is based on domain, i. e., expert knowledge, which suggests that, e. g., the ratio or difference of two components on the input side is related to some characteristic on the output side. The approach outlined below describes how this hypothesis can be made in a systematic way and checked against the existing experimental data (see [Figure 37.1](#9783111334578_008891.xhtml_b_9783111334608-045_fig_001)).

![](graphic/converted/b_9783111334608-045_fig_001.jpg)

Figure 37.1 Using a model to connect the *inputs* and *outputs* of a system under study.

## Solution

Use the gplearn package[¹](#footnotes.xhtml_fn_108) to implement genetic programming in Python. In particular, it focuses on solving symbolic regression problems. The latter is a machine learning technique that aims to identify an underlying mathematical expression that best describes a relationship.

The key idea is as easy as selecting the basic inputs and *the* output. In our case, we select the relative contents of components A, B and C as the inputs and the measured pull-off force as the output.[²](#footnotes.xhtml_fn_109) In addition to inputs and outputs, we need to define (or allow) a certain set of functions according to which the inputs can be combined. As shown in code section [37.1](#9783111334578_008891.xhtml_b_9783111334608-045_fig_002), we allow addition, subtraction, multiplication and division, among others, to generate new features based on the relative contents of A, B, and C. Given these settings, gplearn begins by building a population of naive random formulas to represent a relationship between the known independent variables, i. e., inputs and their dependent variable targets, i. e., outputs in order to predict new data.

![](graphic/converted/b_9783111334608-045_fig_002.jpg)

Listing 37.1  Using gplearn to model relationships between inputs and measured experimental outputs.

In order to assess the quality of the resulting model, there are basically two modes of operation, both of which rely on real experimental data (see [Figure 37.2](#9783111334578_008891.xhtml_b_9783111334608-045_fig_003)).

![](graphic/converted/b_9783111334608-045_fig_003.jpg)

Figure 37.2 Comparison of experimental and gplearn-predicted values of pull-off force.

*   Use only a part of the experimentally available data for building the gplearn model and use the observations *unknown* to the model for validation. This has the disadvantage of not using all the experimental evidence to build the best possible model. However, we get an estimate of the quality of the model based on *existing* experimental data.[³](#footnotes.xhtml_fn_110)

*   Use all experimentally available data to build the gplearn model. This will give you the best possible model based on the all the experimentally available evidence. Using this approach, there is no possibility to assess the model in terms of prediction quality.[⁴](#footnotes.xhtml_fn_111)

The latter approaches differ only in the time at which validation experiments are available. Either they are already known at the time of modeling (scenario 1) or they are known only after additional experiments (scenario 2). Interestingly, this is a matter of choice – at least for projects currently in progress.

## Discussion

Since the symbolic regression approach used in gplearn is a machine learning technique, the quality of the model and the corresponding agreement with actual observed values will increase with the amount of data available, i. e., observations. Therefore, it is recommended to keep track of certain quality metrics over the course of the project. A basic one could be the deviation of the actual measured values from the predicted value of a model taking into account all previous observations.

After a certain number of experiments, this value is expected to equal a certain value, ideally zero. The quality of your model does not change any more. It does not get worse, nor does it get better with additional experiments. In other words: You will not gain more insight within experimental error by conducting more experiments. You’ve learned what there is to learn in the system, given the available equipment. If you reach this point “too early”, it’s probably time to reconsider the ability of your analysis tools to resolve changes in the observed characteristics induced by varying the inputs.

## Further reading

Detailed documentation of the gplearn package, including basic and advanced use cases, is available online.[⁵](#footnotes.xhtml_fn_112)

# 38 Playing with the model or “what if”

## Problem

You have an existing model (see Concept [37](#9783111334578_008891.xhtml_b_9783111334608-045) of generating a model using gplearn) relating your inputs (such as relative component contents, processing parameters, and storage conditions) and outputs (responses such as characteristics considered relevant to your research question), and you want to obtain predictions of characteristics *assuming* a given combination of inputs, supported by existing experimental evidence.

## Context

Sticking with the model of a bridge “connecting” the inputs and outputs of *conducted* experiments introduced in Concept [37](#9783111334578_008891.xhtml_b_9783111334608-045), here we use it in a different manner. Assuming that the model is valid,[¹](#footnotes.xhtml_fn_113) we can get predictions of the outputs to be expected given a certain set of inputs, as indicated in [Figure 38.1](#9783111334578_009104.xhtml_b_9783111334608-046_fig_001).

![](graphic/converted/b_9783111334608-046_fig_001.jpg)

Figure 38.1 Using the model to obtain predicted values of outputs. The approach can be used to identify the most promising candidates to prepare and characterize in the lab.

But why is this relevant? The advantage of using the model to “obtain” results compared to the traditional approach of going to the lab is *not* having to go to the lab and saving considerable amounts of time spent and raw materials used. Rather than performing these experiments in reality, let the model do the work based on already existing experimental data. In real life, this approach can be used in a number of ways. For example, if you only have a limited amount of raw materials to run three more experiments, but you have an initially planned set of ten experiments remaining, you need to prioritize. Why not use the predicted characteristics of these ten formulations to select those for the actual experiments that result in the most desired characteristics? In this sense, model experiments and real experiments can *and* should be used hand in hand.

## Solution

Use the previously generated model (see Concept [37](#9783111334578_008891.xhtml_b_9783111334608-045)) saved to a *pickle* file and define a function to obtain a prediction of a response value given a defined relative composition of the formulation. As shown in code section [38.1](#9783111334578_009104.xhtml_b_9783111334608-046_fig_002), the function get_prediction_for is therefore defined. Calculated predictions can be used either to compare a predicted value with its corresponding truly available experimental counterpart, if any, or to generate a “map“ of expected, i. e., predicted values within the given input range.[²](#footnotes.xhtml_fn_114)

![](graphic/converted/b_9783111334608-046_fig_002.jpg)

Listing 38.1  Predicting experimental responses, i. e., outputs given a previously generated model based on your experimental data.

The predicted values of the response variable are shown in the ternary plot of [Figure 38.2](#9783111334578_009104.xhtml_b_9783111334608-046_fig_003).

![](graphic/converted/b_9783111334608-046_fig_003.jpg)

Figure 38.2 Experimentally observed values of the characteristic *peak position* shown next to the predicted values as obtained from the previously derived gplearn model.

Try some of the indicated options (coarse, fine, very fine, very very fine) for grid spacing in the ternary plot by removing the corresponding comment in code section [38.1](#9783111334578_009104.xhtml_b_9783111334608-046_fig_002). Additionally, try using the get_prediction_for for another of the available model_nr options.

## Discussion

There is little to say about the complementary approach of using model predictions and physically conducted experiments.

*   Predictions of characteristics can be used to select the “most promising” candidates based on the experimental evidence available to date.

*   The deviation between the predicted value of a feature and its actual experimental value can be understood as a measure of model quality.

*   Additionally collected experimental evidence should be included to the experiment to obtain a better description of experimental reality.[³](#footnotes.xhtml_fn_115)

*   Consider the prediction of characteristics related to a composition / process combination and validating them through experimentation as an iterative process. Ideally, the deviation between predictions and experimental values should decrease with increasing number of experiments.[⁴](#footnotes.xhtml_fn_116)

The concept of iterative prediction, running the proposed experiments, and recalculating the model is outlined in [Figure 38.3](#9783111334578_009104.xhtml_b_9783111334608-046_fig_004).

![](graphic/converted/b_9783111334608-046_fig_004.jpg)

Figure 38.3 Conceptual sketch of iterative model building, predicting experimental results, conducting these experiments to prove/falsify the model predictions, and incorporating the new experimental values into the model.

## Further reading

The same principle is also used in Concept [39](#9783111334578_009313.xhtml_b_9783111334608-047), where the visualization is achieved using a *jupyter notebook*.

# 39 Playing with the model or – jupyter notebook

## Problem

You want to obtain predictions from an experimentally backed model using a Graphical User Interface (GUI) to improve your understanding of the system being analyzed.

## Context

Creating a data-driven model is an essential part of any modern R&D project that aims to shed light on the interaction of mixed components. As indicated in Concept [38](#9783111334578_009104.xhtml_b_9783111334608-046), “playing” is an integral part of understanding the implications for real-world applications. Therefore, a readily accessible way to generate predictions based on the model other than explicitly typing in the relative contents of a formulation for which a particular characteristic is to be predicted.

## Solution

Use the notebook-package[¹](#footnotes.xhtml_fn_117) as a web-based notebook environment for interactive computing with Python. It can be installed with pip via pip install notebook and started from the console with the command jupyter notebook.

Within these interactive notebooks, basic GUIs (see [Figure 39.1](#9783111334578_009313.xhtml_b_9783111334608-047_fig_001)) can be easily built to define, e. g., the relative compositions of a formulation using sliders.[²](#footnotes.xhtml_fn_118)

![](graphic/converted/b_9783111334608-047_fig_001.jpg)

Figure 39.1 Screenshot of the resulting GUI obtained by jupyter notebook.

In code section [39.1](#9783111334578_009313.xhtml_b_9783111334608-047_fig_002), the creation of a basic input GUI is shown next to the calculation and basic visualization of a calculated model result. For simplicity, the raw material related cost of the formulation is calculated based on the relative contents and a defined price of the components.[³](#footnotes.xhtml_fn_119)

![](graphic/converted/b_9783111334608-047_fig_002.jpg)

Listing 39.1  Building a basic GUI in jupyter notebook.

Three sliders a, b and c have been created to define the composition of the formulation. As a boundary condition, the content of component C is calculated to complement components A and B to a relative content of 1\. Every time one of the sliders is moved, the material cost associated with that composition is calculated as a simplified model function.

Replace the trivial model in the code above with the model used in Concept [38](#9783111334578_009104.xhtml_b_9783111334608-046).

## Discussion

As mentioned above, jupyter notebooks are a widely used and appreciated way of using Python interactively via a GUI. Code is run within cells, plots are displayed right below the defining code and the entire script can be enhanced via Markdown to add further details, though processes and information that make the content easier to understand at a later point in time. Also, jupyter notebook is common for learning purposes, starting with the journey in the Python world.[⁴](#footnotes.xhtml_fn_120)

To run the jupyter notebook file directly, the command jupyter notebook path_to_file can be run from the command line.

## Further reading

If you prefer to use conventional Python files instead of a jupyter notebook, the latter can be converted into a Python file with the following command:

![](graphic/converted/b_9783111334608-047_fig_003.jpg)

# 40 Playing with the model or – voila

## Problem

You want to obtain predictions from an experimentally validated model using a standalone GUI to increase your understanding of your system.

## Context

As stated in the previous Concept [39](#9783111334578_009313.xhtml_b_9783111334608-047), creating and “playing” with a model is an essential part in R&D projects. Having a *standalone* GUI at hand just adds a further layer of convenience on top of the previous state.

## Solution

Use the voila package[¹](#footnotes.xhtml_fn_121) to turn an interactive jupyter notebook as described in Concept [39](#9783111334578_009313.xhtml_b_9783111334608-047) into standalone applications that run in the web browser.

To run the standalone application in the browser, execute

![](graphic/converted/b_9783111334608-048_fig_001.jpg)

in the command line.

Alternatively, the application can also be launched using a batch-script as outlined in code section [40.1](#9783111334578_009490.xhtml_b_9783111334608-048_fig_001).[²](#footnotes.xhtml_fn_122)

![](graphic/converted/b_9783111334608-048_fig_002.jpg)

Listing 40.1  Run a jupyter notebook as a standalone application using voila.

The GUI displayed in the browser is shown in [Figure 40.1](#9783111334578_009490.xhtml_b_9783111334608-048_fig_002). The sliders in the top section serve to set the relative contents of the formulation components A and B. As in the previous concept, component C is calculated to complement the formulation. As the sliders are moved, a simplistic model for the raw material cost is also created.[³](#footnotes.xhtml_fn_123) Corresponding to the selected composition it is calculated and shown as textual information.

![](graphic/converted/b_9783111334608-048_fig_003.jpg)

Figure 40.1 Screenshot of the standalone voila application in the browser.

## Discussion

Using voila on top of juypter notebooks adds a layer of convenience for *using* a GUI without additional clutter. It allows for having a clean interface and focus on the actual (scientific) content of your work. It can be considered as one of the “later stages” of working with your experimental data. Only when you know exactly what should be displayed, it makes sense to build this type of interface. Using voila, however, you are somewhat further away from your data. In this sense, its use can be considered a trade-off and its benefits should be evaluated on a case-by-case basis.

## Further reading

A gallery of usage examples for voila is available online.[⁴](#footnotes.xhtml_fn_124)

# 41 Playing with the model or – streamlit

## Problem

You want to get predictions from a model (supported by experimental determined findings) using a standalone GUI to increase your understanding of your system.

## Context

As stated in the previous concept [39](#9783111334578_009313.xhtml_b_9783111334608-047), creating and “playing” with a model is an essential part in R&D projects. Having a *standalone* GUI at hand just adds another layer of convenience on top of the previous state.

## Solution

Use the streamlit-package[¹](#footnotes.xhtml_fn_125) to build and share applications based on your (scientific) data.

To install via pip, use the command ![](graphic/converted/b_9783111334608-049_ineq_001.jpg). The success of the installation can be verified with the command ![](graphic/converted/b_9783111334608-049_ineq_002.jpg), which opens up the introductory application shown in [Figure 41.1](#9783111334578_009643.xhtml_b_9783111334608-049_fig_001) in the browser.

![](graphic/converted/b_9783111334608-049_fig_001.jpg)

Figure 41.1 The application displayed in the browser upon calling streamlit hello.

As a next step, we build the script including the widgets provided by the streamlit package. When a slider is moved, button clicked or the user interacts in any other way with the interface, the entire script is re-run.[²](#footnotes.xhtml_fn_126) To call the script and open the application in the browser, we can run

![](graphic/converted/b_9783111334608-049_fig_002.jpg)

in the command line. As in the case of the voila-app (see Concept [40](#9783111334578_009490.xhtml_b_9783111334608-048)), a streamlit GUI can be started using a batch-script as shown in code section [41.1](#9783111334578_009643.xhtml_b_9783111334608-049_fig_002). The first step is to activate the desired Python environment, change to the directory where the streamlit application is located and call it with the command streamlit run with the name of the file as argument.

![](graphic/converted/b_9783111334608-049_fig_003.jpg)

Listing 41.1  Running a streamlit application using a *batch*-script.

The resulting app includes some coupled sliders to define the relative composition of our ternary formulation consisting of components A, B and C, similar to the one shown in Concept [40](#9783111334578_009490.xhtml_b_9783111334608-048). The corresponding code is given in code section [41.2](#9783111334578_009643.xhtml_b_9783111334608-049_fig_003).

![](graphic/converted/b_9783111334608-049_fig_004.jpg)

Listing 41.2  Source code for the streamlit GUI.

Sticking with the trivial cost model, we now have the option to choose either an *optimistic* or *pessimistic* cost scenario from the sidebar (see [Figure 41.2](#9783111334578_009643.xhtml_b_9783111334608-049_fig_004)). In addition, we choose to visualize the formulation in terms of either relative content or relative cost contributions, depending on the user’s choice.

![](graphic/converted/b_9783111334608-049_fig_005.jpg)

Figure 41.2 The resulting streamlit GUI for visualizing the component and cost composition of ternary formulations according to user input.

## Discussion

To make the transition from conventional scripting, which marks the entry point to the Python-world for many natural scientists, to building applications, the use of streamlit is highly recommended. It allows you to maintain the “script-like” nature of your code. To transition, run your script with the command

![](graphic/converted/b_9783111334608-049_fig_006.jpg)

and wait for the browser to open. As you add interactivity feature by feature, the streamlit application changes and grows on reload. You want to be able to change, e. g., the relative content of a formulation’s component? Just replace the so far existing fixed number variable with a slider (see code section [41.2](#9783111334578_009643.xhtml_b_9783111334608-049_fig_003)). Similarly, changing scenarios, i. e., can be achieved by selecting from several discrete options in drop-down menus. Depending on your use case, there may be more relevant widgets for your application. Again, the extensive online documentation is a valuable source of information.[³](#footnotes.xhtml_fn_127)

## Further reading

For information on deploying, managing, and sharing an application in the Community Cloud, see Concept [47](#9783111334578_011103.xhtml_b_9783111334608-056).

# 42 Dealing with too few experiments

## Problem

You want to build a model based on experimental data, but there aren’t enough experiments (yet).

## Context

Unlike traditional *data science* topics, one of the main challenges in *science data* is the lack of – caution: buzzword! – “big data”, i. e., large number of *observations*. Unlike in, e. g., purchase-related or user activity-related data, experimental data does not come incidentally. Experiments need to be thoroughly planned (with a purpose) (Concept [26](#9783111334578_006685.xhtml_b_9783111334608-031) and Concept [27](#9783111334578_006947.xhtml_b_9783111334608-032)), carefully conducted and precisely analyzed. It’s only then that you arrive at the starting point for data science-like activities. In other words: Observations, i. e., experiments are costly and typically involve a considerable amount of – paid – work time. Therefore, it is understandable that experimental high-quality experimental data is, ironically, the scarcest resource in many data science projects in the natural sciences, such as those conducted in (more or less) routine settings like industrial formulation research.

## Solution

Combine the statistical *bootstrapping* method with your knowledge of the experimental processes used.

In a broader sense, bootstrapping belongs to the class of *resampling methods*. The key idea is to model the characteristics of an overall system from a pre-existing set of (experimental) data. More technically, bootstrapping assumes that the inference of a population from sample data can be modeled by *resampling with replacement* already existing sample data, as show in [Figure 42.1](#9783111334578_009858.xhtml_b_9783111334608-050_fig_001).

![](graphic/converted/b_9783111334608-050_fig_001.jpg)

Figure 42.1 Schematic of the bootstrapping concept: Characteristics of the overall system can be inferred by resampling from an existing subset “with replacement”.

Essentially, bootstrapping allows you to do more with less. In our case, we can address the issue of (always) having too few experiments at hand. Using a bootstrapping-like approach, we can obtain a better picture of the “true” relationship between experimental inputs and corresponding outcomes by building on actually conducted experiments combined with (statistical) knowledge of the experimental process. Thereby we can generate additional (you might as well call them “synthetic”) experiments, which can be used in creating an improved model.

Let’s dive into the question of the basic assumptions that allow us to do this. In the end, it’s the realization that even chemistry and materials science are – at least in the context of the field covered and formulated here – not exact sciences. Uncertainties lurk at both ends of *inputs* and *outputs* as indicated in [Figure 42.2](#9783111334578_009858.xhtml_b_9783111334608-050_fig_002). Sources of uncertainty at both ends of the experimental chain are related to questions such as

*   Were the compounds precisely weighed as planned?

*   Were accurately weighed in compounds properly documented?

*   Do the compounds used meet the declared specifications?

*   Are the containers and equipment used free from traces of previous experiments?

*   Have the materials been subjected to certain aging effects?

*   Has the analytical equipment been properly calibrated and maintained?

*   Has the analytical equipment been operated adequately?

These are certainly only a few of the considerations to be taken into account.[¹](#footnotes.xhtml_fn_128) Now that there are all too many potential sources of error, there are essentially two ways of dealing with these circumstances. Either you want to eliminate all of them, which doesn’t make much economic sense, and worse, we end up with even fewer experiments. Alternatively, we can embrace the knowledge provided by these uncertainties and leverage them to add insights to our few, but already existing experiments.

![](graphic/converted/b_9783111334608-050_fig_002.jpg)

Figure 42.2 Bootstrapping as an interpretation of experimental uncertainty.

In the following we’ll start with the experiments that have actually been conducted and “envision alternative endings and beginnings” for them, taking into account the uncertainties associated with either the input or the output side.

On the *input* side, uncertainties mostly arise from the precision with which a plan can be turned into reality. For simplicity, let’s assume, that the specified masses are weighed in with a precision of 0.25 g. Depending on your actual processes, the uncertainties may be larger or smaller, depending on the rotational speed of the mixing devices, the storage temperatures applied and much more. Also, these limits can be increased above a certain reasonable threshold to learn more about your systems. Interestingly, this is also the part where interpersonal aspects come into play. A pessimistic person has less confidence in the work of others and may define a larger potential error range here, while a more positive person may go down to the precision specified on the scale in the example above.

As shown in code section [42.1](#9783111334578_009858.xhtml_b_9783111334608-050_fig_003), we select the first 15 experiments as given and want to generate additional experiments based on the *planned* weighted samples. Considering a batch size of 100 g each, we assume that the maximum individual error of each weighing step is 0.75 g. Therefore, we assume that the mass of each actual component can be lower or higher up to this value, independent of the contents of the other components. For simplicity, we will just draw a random value that increases or decreases the planned mass. In the given example, we end up with a total of 60 formulations based on the 15 experiments actually performed. The 45 generated experiments can be considered as “alternative experiments” that you might even have conducted without realizing it.

![](graphic/converted/b_9783111334608-050_fig_003.jpg)

Listing 42.1  Incorporating bootstrapping in natural scientific exponents.

Adjust the code to create more, e. g., 30 or 1000 generated experiments based on the initial 15 actually performed experiments. How does the plot corresponding to [Figure 42.3](#9783111334578_009858.xhtml_b_9783111334608-050_fig_004) change? Does this match your intuition as a natural scientist?

In the code above, only the input side has been considered. Uncertainties on this side arise from either the (specified) (im)precision of the devices involved, or the precision of the execution of a plan – in this sense a human factor. Therefore, the maximum uncertainty range has to be *assumed* to a certain extent rather than it can be precisely measured.

On the other hand, the *outputs*, i. e., extracted characteristics (such as peak positions, viscosities, etc.), the maximum error relevant for the calculation of uncertainties can be obtained by repeating a *measurement* for one and the same sample multiple times.[²](#footnotes.xhtml_fn_129) Based on these replicates, a maximum error for the evaluation of uncertainties can be determined.

Finally, the randomly modified inputs combined with the corresponding randomly modified outputs will give you access to numerous additional “alternative endings” of your experiments that you just did not observe for statistical reasons. But still, based on some existing experiments and some process knowledge, the problem of having too few observations at hand can be greatly alleviated.

![](graphic/converted/b_9783111334608-050_fig_004.jpg)

Figure 42.3 Alternative “generated” ternary formulations taking into account typical process errors based on the originally “assumed” experiment.

## Discussion

The question may arise as to why (or why not) it makes sense to draw a random uniformly distributed uncertainty from a certain range in order to modify the intended input values and observed outputs. A striking reason to stick with this procedure is the recognition of the fact, that we are not certain that our *anker point*, the actually conducted experiment itself has been prepared strictly according to plan, and that the observed experimental result (or derived characteristic) is at the center of a now-uniform distribution.[³](#footnotes.xhtml_fn_130) At least this seems to be the case in most real-world scenarios, and especially when trying to make sense of historical data in an *a posteriori* fashion.

What should be considered in this approach? First and foremost, it is critical that the “true” experimental *anker points* are sufficiently far apart from each other. Only then, the experimental methods will be able to resolve the effects induced by modifying either some aspects of the studied composition and/or the processing parameters applied. The aim of the concept outlined above is to transform an initially “hard”, measured experimental value into a “cloud” of potential alternative outcomes that might have occurred taking into account both errors on the input and processing side as well as characterization errors. An outline of the process is shown in [Figure 42.4](#9783111334578_009858.xhtml_b_9783111334608-050_fig_005).

![](graphic/converted/b_9783111334608-050_fig_005.jpg)

Figure 42.4 Relation between planned input and measured output. Taking into account the bootstrapping approach, the individual points are “softened” into a “cloud” of possible alternative outcomes.

## Further reading

For an introduction to bootstrapping, see *Bootstrap Methods- With Applications in R*[⁴](#footnotes.xhtml_fn_131) and *Bootstrapping- An Integrated Approach with Python and Stata*.[⁵](#footnotes.xhtml_fn_132)

# 43 Solving the reverse problem applying multiobjective optimization

## Problem

You want to obtain recommendations on which and how to mix certain components to obtain derived characteristics supported by experimental data.

## Context

So far, we have used our more (experimental characteristics) or less (unit cost) complex models to obtain a predicted value assuming certain inputs in terms of formulation composition. In other words, we have been answering questions of type: *If we choose a defined mixture of components A, B and C, what is the cost and what are the expected experimental properties (based on the existing experimental data and the models built on it)?*

Certainly, this is a nice tool, but in most cases the more relevant questions are formulated the other way around, such as: *What is the composition of a mixture with a maximum unit cost of X, for which a certain viscosity of Y is not exceeded and the pull-off force is at least Z?* In addition to cost and scientific considerations, additional constraints may be introduced at later stages of a project, such as the need to stay below a critical level of a certain component to stay within a regulated regime of classification requirements for an end customer product.

In technical terms: We use multiobjective optimization with constraints.

## Solution

Use the pymoo-package[¹](#footnotes.xhtml_fn_133) for leveraging multiobjective optimization in Python.

The idea behind the pyoomo package is to provide as list of constraints for, e. g., a maximum cost and a minimum open time requirement. Based on the available models, the tool will provide a list of possible input configurations (also referred to as *design space*) to achieve the desired output (also referred to as *objective space*) – if feasible – as shown in code section [43.1](#9783111334578_010135.xhtml_b_9783111334608-051_fig_001). To stick with the earlier image of a model as a “bridge” between inputs and outputs (see [Figure 37.1](#9783111334578_008891.xhtml_b_9783111334608-045_fig_001) in Concept [37](#9783111334578_008891.xhtml_b_9783111334608-045)). We will now walk over the bridge from the other direction, i. e., from right to left.

![](graphic/converted/b_9783111334608-051_fig_001.jpg)

Listing 43.1  Optimizing for multiple targets under constraints using the pymoo package.

Note that pymoo allows you to tune numerous parameters and draw different conclusions and recommended actions from the same underlying experimentally supported model, depending on the chosen constraints. In the above code snippet we leveraged *inequality constraints* such as “the relative content of component B must remain below a certain threshold” next to the equality *equality constraint* that “the relative content of all components used must add up to one”. Further constraints can be added to the optimization as required.

Increase the values specified as pop_size and in the get_termination function to check the impact on the number of predicted values obtained. You can also try to add additional (in)equality constraints.

## Discussion

A basic assumption of the presented approach is the independence of the models. This means that each characteristic, i. e.,output can be described by the corresponding input. In other words: Given a certain set of inputs (in our case merely the relative composition of components A, B and C), we can obtain a prediction for a first property, a prediction for a second property, and so on. The observation that there may be a correlation or even causality between some of the output characteristics (see Concept [44](#9783111334578_010406.xhtml_b_9783111334608-052)) is not relevant in this scenario.

An alternative package for the purpose of multi-objective optimization is pyomo.[²](#footnotes.xhtml_fn_134)

Please note that pymoo is just another tool. Its purpose is to provide a list of options to choose from. In general, pymoo is used to create a link between the *design space* and the *objective space* taking into account the specified constraints. Even though the constraints typically narrow the possibilities dramatically, there may still be numerous “solutions” to choose from. At this point, choosing *your* solution is again a matter of choice/preference.

![](graphic/converted/b_9783111334608-051_fig_002.jpg)

Figure 43.1 Optimal solutions identified by the pymoo-package. Each points corresponds to a solution to the multiobjective optimization problem. The “starred” solution represents the preferred one from this set assuming equal importance of the optimization targets for *f*1 and *f*2.

In the example for introducing the relation between *design space* and *objective space*, a certain constellation of inputs *x*1 and *x*2 is connected to a combination of outputs *f*1 and *f*2 (see [Figure 43.1](#9783111334578_010135.xhtml_b_9783111334608-051_fig_002) and [Figure 43.2](#9783111334578_010135.xhtml_b_9783111334608-051_fig_003)). Due to the assumed constraints, there’s a “gap” in both the design and objective space. Interestingly, the “best” solution may move from one edge of the gap to the other depending on the weighting of the importance of satisfying the constraints connected to outputs *f*1 and *f*2.

![](graphic/converted/b_9783111334608-051_fig_003.jpg)

Figure 43.2 Solutions identified by pymoo and highlighted design (starred) assuming a 10:1 weighting of multiobjective optimization goals. In a real-world scenario, this corresponds to, e. g., obtaining recipes for which reducing cost is “more important by a factor of x” compared to meeting a particular experienced property criterion.

# 44 Ensuring the envisioned causality

## Problem

You have a hypothesis regarding the causal relationship between inputs, observed outputs, or just between outputs exclusively that you want to verify / falsify based on existing experimental data.

## Context

Having a statistical model is great, understanding causality, i. e.,the *why*, is even what an “understanding” of a particular system is tied to in the mental model of a scientist. This means that even if a perfectly functional “statistical” model is available, a scientist will not be fully satisfied unless he or she understands the *why* of the interactions.

## Solution

Use the dowhy-package (read as *do why?*)[¹](#footnotes.xhtml_fn_135) for conducting causal inference, which supports explicit modeling and testing of causal assumptions.

The idea behind the dowhy-package is to draw cause-and-effect relationships between variables and outcomes. Along with this assumed relationship comes a mental model referred to as *causal graph*, which represents the causes or influences between observables. This graph can also be understood as a hypothesis formulated by a scientist with a certain level of domain knowledge. The dowhy package merely helps to check whether the available data contradicts the specified hypothesis as written down about the causal graph.

The package’s easily accessible *four-step interface* aims to encourage causal thinking and analysis in non-experts in the field of machine learning via

1.

modeling a causal inference problem taking into account domain knowledge and assumptions, i. e., creating a *causal graph*,

2.

identifying an expression for the causal effect considering the assumptions made in the previous step, i. e., the *causal estimand*,

3.

estimating the expression using statistical methods, such as matching or instrumental variables, and finally

4.

testing the validity of the estimate using a variety of robustness checks.

In the following example, a set of synthetic data is generated via dowhy and analyzed using the four-step approach introduced above. The data generation and basic visualization is given in code section [44.1](#9783111334578_010406.xhtml_b_9783111334608-052_fig_001).

![](graphic/converted/b_9783111334608-052_fig_001.jpg)

Listing 44.1  Using dowhy for causal analysis.

In summary, we have proposed a hypothesis represented by a *causal graph* (see [Figure 44.1](#9783111334578_010406.xhtml_b_9783111334608-052_fig_002)) and used the rigorous approach provided by dowhy to check whether the so far available (experimental) data contradict this hypothesis. The refutation by the chosen methods confirms the causal effect between viscosity and power in our example (see [Figure 44.2](#9783111334578_010406.xhtml_b_9783111334608-052_fig_003)).

![](graphic/converted/b_9783111334608-052_fig_002.jpg)

Figure 44.1 Causal graph representing a hypothesis on the relationship between experimental parameters and results; in terms of causal analysis, *Performance* is considered as the *outcome*, *viscosity* as the *treatment* and *temperature* as a *common cause* influencing both viscosity and performance. The question to be answered in the following is whether viscosity (*treatment*) has a causal effect on the observed values of performance (*outcome*), taking into account all available data.

![](graphic/converted/b_9783111334608-052_fig_003.jpg)

Figure 44.2 Visualization of the causal relationship between performance (outcome on the y-axis) and viscosity (treatment on the x-axis) based on the results of dowhy.

In general, *data* is *not* fitted to a model, but model parameters are adjusted or “tuned” to “fit” the experimental results as represented by the collected *data*.

## Discussion

Working with the concept of *causal inference* brings both benefits and challenges.

The previously introduced *causal graph* is to be understood as the underlying (mental) model or hypothesis that is tested “against” the available experimental data. Fortunately, natural scientists create these models regularly in their heads anyway. It is also a step in the overall process of making sense of the relationships within a particular system, where data science methods and expert knowledge or “gut feeling” come together. If you already have some hypotheses, you map them out as a causal graph and test them against your existing data. The challenge associated with these models is that they are only rarely written down that thoroughly and mostly exist exclusively in the minds of a few individuals. Pinning them down visually has several advantages, including

*   wider and clearer accessibility of the model to colleagues and coworkers fostering higher quality exchange and discussion,

*   the possibility of time-stamped documentation for subsequent visualization of hypothesis evolution, and

*   the possibility for systematic verification of the described hypothesis based on experimental data.

It is crucial to acknowledge that a hypothesis, i. e., causal graph cannot be actively proven correct. Only existing experimental data can be found to be inconsistent with the proposed causal graph. In this sense, the only thing that causal inference can provide is the falsification of a hypothesis described in terms of a causal graph, given (a limited amount of) experimental data. Therefore, if a causal graph has not *yet* been falsified, it could mean that the hypothesized model is actually true, or that you just have not collected sufficient experimental data to falsify it yet. So even given this additional tool, the judgement of experienced scientists is still required.

## Further reading

A pioneer in the world of *causal analysis* is Judea Pearl. In his *Book of why* he provides a both informative and entertaining overview of the topic and some reasons why this approach has probably not found its entry into routine natural scientific work. More information in greater detail related to the latest version of dowhy is available online.[²](#footnotes.xhtml_fn_136)

# Sharing the project

After you have developed a set of useful functions and tools for your personal daily use, you might consider sharing your progress with colleagues at your institution or simply have an easy option to return to it for later or use another device.

# 45 Building files for distribution

## Problem

You have a collection of what you consider to be useful functions and you would like to share them with your colleagues, so that they do not waste their time reproducing existing work.

## Context

Let’s face it: At some point in your work as a natural scientist you wonder if you are really the first person to try to perform a specific procedure based on an existing experimental file such as parsing its contents for comparison with files of the same type corresponding to other samples. You probably are not. Also, this is something that the vendor of particular piece of equipment should have thought of, not you. In reality, however, in order to be a productive scientist who relies on the foundation of solid data, you’ll need to acquire some skills in this area as well. In fact, natural scientific research and development skills seem to be tied to data management and analysis skills more than ever in recent years.

## Solution

Use the poetry-package[¹](#footnotes.xhtml_fn_137) to package and distribute your code.

With the appropriate *toml* file at hand (see Concept [12](#9783111334578_004044.xhtml_b_9783111334608-015)), building the source and wheels archives is as simple as navigating to the project folder and running the

![](graphic/converted/b_9783111334608-054_fig_001.jpg)

command. Upon completion, a folder named *dist* will be created at the level of the *toml* file, containing the *.tar.gz* and *.whl* files. These can be distributed and used for installation. The files also contain information about the version of the generated package, in our case *0.1.0* (see screenshot [Figure 45.1](#9783111334578_010704.xhtml_b_9783111334608-054_fig_001)).

![](graphic/converted/b_9783111334608-054_fig_002.jpg)

Figure 45.1 Files generated in the *dist* folder by the command poetry build.

## Discussion

There are numerous ways to package Python projects besides the one suggested by the Python Packaging Authority (PyPA).[²](#footnotes.xhtml_fn_138) As outlined in a blog article,[³](#footnotes.xhtml_fn_139) available Python packages focus on environment management, Python version management, package management, package building and publishing, or combinations of these. Depending on your focus of work, some tools may be more relevant to your work than others.

## Further reading

The generation of files for distribution can be restricted to either *wheel* or *sdist* using the –format option of the poetry’s build command.[⁴](#footnotes.xhtml_fn_140)

# 46 Pushing to package indices

## Problem

You want to share a collection of – considered useful – functions as a Python package via a package index, so that colleagues and/or the Python community do not waste their time reproducing existing work.

## Context

Typically, you’ve been exposed to The Python Package Index (PyPI) as a repository and source of software developed and shared by the Python community early in your learning of Python. Once you feel ready to contribute something to this community, there’s an opportunity to change roles from user to package author.

All you need for this, is an account on PyPI.

To understand the process of publishing a package, it is highly recommended to use TestPyPI instead of PyPI. As the name suggests, it is a separate instance of the The Python Package Index that allows you to try out distribution tools and processes without affecting the real index. Therefore, publishing to TestPyPI will be demonstrated below.

## Solution

To publish a package to a package index, we need an account from the appropriate index’ site and poetry configured accordingly.

Navigate to [https://test.pypi.org/](https://test.pypi.org/), register for an and account and login (see [Figure 46.1](#9783111334578_010851.xhtml_b_9783111334608-055_fig_001)).

![](graphic/converted/b_9783111334608-055_fig_001.jpg)

Figure 46.1 Screenshot of the TestPyPI landing page.

As the next step, we need to obtain a token from TestPyPI for being able to publish the created package in the following. Therefore, we can either follow the link to [https://test.pypi.org/manage/account/token/](https://test.pypi.org/manage/account/token/) or navigate there via the *Account Setting* page to get to the page shown in [Figure 46.2](#9783111334578_010851.xhtml_b_9783111334608-055_fig_002).

![](graphic/converted/b_9783111334608-055_fig_002.jpg)

Figure 46.2 Creating a token in TestPyPI.

Next, we need to specify in poetry where to publish the package and which credentials to use. The repository or *index* to publish to is declared via the poetry config command. Here we want to refer to TestPyPI as *test-pypi* and set [https://test.pypi.org/legacy/](https://test.pypi.org/legacy/) as the as the Application Programming Interface (API) endpoint, to which the files will be uploaded. Overall, the following command needs to be run to configure poetry for publishing to the dedicated endpoint of TestPyPI.

![](graphic/converted/b_9783111334608-055_fig_003.jpg)

Once we have specified where we want to publish to, we need to specify how and under which user account we want to do it. The previously obtained token can be connected with the *test-pypi* repository in poetry using the command

![](graphic/converted/b_9783111334608-055_fig_004.jpg)

where ![](graphic/converted/b_9783111334608-055_ineq_001.jpg) represents the one-time visible token that is displayed after pressing the *Create token* button shown in [Figure 46.2](#9783111334578_010851.xhtml_b_9783111334608-055_fig_002). To finally publish the built package to TestPyPI, we navigate to the directory where the package’s *toml* file is located and execute the command

![](graphic/converted/b_9783111334608-055_fig_005.jpg)

After a notification in the console, the newly published package is visible in the *Your projects* section of your TestPyPI account.

## Discussion

As mentioned before, the purpose of TestPyPI is to familiarize yourself with the process of publishing custom built Python packages to an index. If you decide to publish to the “true” PyPI, the following steps from the above procedure requires some minor adjustments:

*   Create and log in to your account at [https://pypi.org/](https://pypi.org/).

*   Get your token from [https://pypi.org/manage/account/token/](https://pypi.org/manage/account/token/).

*   Store the obtained token in poetry using the command

    ![](graphic/converted/b_9783111334608-055_fig_006.jpg)

    where “pypi-XXXXXXXX” represents the token obtained earlier.

*   Publish to PyPI using the command

    ![](graphic/converted/b_9783111334608-055_fig_007.jpg)

    without explicitly stating the repository to publish to.

Note that publishing your project to PyPI with a specific version number is necessarily only possible once. This means that after you have made some additions or changes to the source code, you will not be able to republish your package with the same version number. To help with versioning, poetry provides the version command,[¹](#footnotes.xhtml_fn_141) which shows the current version of the project or “bumps” the version of the project and writes the new version back to *pyproject.toml* if a valid bump rule (such as *major*, *minor* or *patch*) is provided.

## Further reading

In addition to using the publicly accessible package indices PyPI and test PyPI, it’s also possible to host created packages in private repositories.[²](#footnotes.xhtml_fn_142)

# 47 Sharing streamlit applications

## Problem

You want to deploy, i. e., make (publicly) available an application developed using streamlit (see Concept [41](#9783111334578_009643.xhtml_b_9783111334608-049)) to share your findings and knowledge with a particular group.

## Context

Launching a streamlit application via

![](graphic/converted/b_9783111334608-056_fig_001.jpg)

will allow you to open up the application on your local host in the browser. This might be a big step forward for interfacing and understanding *your* data. However, data and information derived from this representation regularly needs to be understood by larger teams. This holds true for most areas of academic and industrial research.

## Solution

Use streamlit[¹](#footnotes.xhtml_fn_143) (see Concept [41](#9783111334578_009643.xhtml_b_9783111334608-049)) in combination with your GitHub account (see Concept [4](#9783111334578_002292.xhtml_b_9783111334608-006)) to share your streamlit applications based on your (scientific) data.

To start deploying the application, run the application as usual with ![](graphic/converted/b_9783111334608-056_ineq_001.jpg) (see Concept [41](#9783111334578_009643.xhtml_b_9783111334608-049)). In the top right corner, you’ll find a *Deploy* button as shown in [Figure 47.1](#9783111334578_011103.xhtml_b_9783111334608-056_fig_001).

![](graphic/converted/b_9783111334608-056_fig_002.jpg)

Figure 47.1 Screenshot of the previously (Concept [41](#9783111334578_009643.xhtml_b_9783111334608-049)) developed streamlit application as displayed in the browser.

From there, you’ll be prompted to choose the *Streamlit Community Cloud* or the *Custom deployment* option according to [Figure 47.2](#9783111334578_011103.xhtml_b_9783111334608-056_fig_002).

![](graphic/converted/b_9783111334608-056_fig_003.jpg)

Figure 47.2 Available options after clicking the *Deploy* button shown in [Figure 47.1](#9783111334578_011103.xhtml_b_9783111334608-056_fig_001).

Continuing with the community cloud option, we are redirected to the [https://streamlit.io/](https://streamlit.io/) sign in page, where we have the option of logging in with a GitHub account (see Concept [4](#9783111334578_002292.xhtml_b_9783111334608-006)) as shown in [Figure 47.3](#9783111334578_011103.xhtml_b_9783111334608-056_fig_003). After granting access (see [Figure 47.4](#9783111334578_011103.xhtml_b_9783111334608-056_fig_004)), streamlit will be able to deploy an application based on the file(s) residing in an existing GitHub repository from [https://share.streamlit.io/](https://share.streamlit.io/).

![](graphic/converted/b_9783111334608-056_fig_004.jpg)

Figure 47.3 Signing in to streamlit using a GitHub account.

![](graphic/converted/b_9783111334608-056_fig_005.jpg)

Figure 47.4 Permission request by streamlit to GitHub.

For deployment, you will need to specify the GitHub repository, branch and files location as shown in [Figure 47.5](#9783111334578_011103.xhtml_b_9783111334608-056_fig_005).

![](graphic/converted/b_9783111334608-056_fig_006.jpg)

Figure 47.5 For deploying a streamlit application in the *Community Cloud*, a GitHub repository, the branch and main file’s path within need to be defined.

After successful deployment, your application will be accessible via the provided Uniform Resource Locator (URL). It’s also possible to specify whether the application should be accessible to *anyone* having the link or only to a selection of users on a list identified by their email addresses. Also, the initially assigned URL can be changed in the community version of streamlit.[²](#footnotes.xhtml_fn_144)

The application is also available via a browser on your smartphone as shown in [Figure 47.6](#9783111334578_011103.xhtml_b_9783111334608-056_fig_006) with a customized Graphical User Interface (GUI).

![](graphic/converted/b_9783111334608-056_fig_007.jpg)

Figure 47.6 The streamlit application deployed in the *community cloud* opened on a smartphone.

## Discussion

It is crucial to provide a *requirements.txt* in case of relying on additional dependencies.[³](#footnotes.xhtml_fn_145)

## Further reading

Additional and up-to-date resources related to streamlit are available in the streamlit blog section [https://blog.streamlit.io/](https://blog.streamlit.io/), the application gallery, and docs.

# Further reading

The following concepts aim to address additional aspects not covered so far. Again, the focus is on making your life as a scientist easier so that you can spend more time on your scientific questions.

# 48 Ensuring code styling via black

## Problem

You have written a piece of code or script that – finally – does what you want it to do, i. e., the content is correct, but the format does not conform to the many conventions and rules suggested by the Python community.

## Context

The coding conventions for the Python code that comprises the standard library in the main Python distribution are summarized in the *PEP8*-document.[¹](#footnotes.xhtml_fn_146) It also serves as a guide and compilation of best practices for writing Python code.

All too often, people tend to neglect these conventions in the heat of the moment, when the focus is on the content of the code rather than its format.

## Solution

Use the black package[²](#footnotes.xhtml_fn_147) to ensure PEP8-compliant opinionated formatting of your code to “save time and mental energy for more important matters“.

After installing black using a package management tool such as pip, navigate to the directory or file you want to format. In this example, we want to format the code of the file shown in code section [48.1](#9783111334578_011385.xhtml_b_9783111334608-058_fig_001). Therefore, we need to navigate to the directory that contains the file and execute the command

![](graphic/converted/b_9783111334608-058_fig_001.jpg)

Listing 48.1  Example code *not* formatted with black.

![](graphic/converted/b_9783111334608-058_fig_002.jpg)

Please note that formatting with black will not modify the name of the file, only its contents.

After completion of the formatting process, the success message shown in [Figure 48.1](#9783111334578_011385.xhtml_b_9783111334608-058_fig_002) is printed to the console.

![](graphic/converted/b_9783111334608-058_fig_003.jpg)

Figure 48.1 Notification of successful code reformatting using black.

As a result, the formatted file (see code section [48.2](#9783111334578_011385.xhtml_b_9783111334608-058_fig_003)), no longer contains double subsequent spaces and superficial line breaks, among other things.[³](#footnotes.xhtml_fn_148)

![](graphic/converted/b_9783111334608-058_fig_004.jpg)

Listing 48.2  Code from code section [48.1](#9783111334578_011385.xhtml_b_9783111334608-058_fig_001) formatted using black.

## Discussion

The black package formats entire files in place. This means that it’s not possible to restrict the formatting to certain lines within a file. As mentioned above, this also implies that only the contents of a file are changed, not its name. The same is true for files and folders when the entire directory is passed to black for formatting.

## Further reading

The code style is fully described online.[⁴](#footnotes.xhtml_fn_149)

# 49 Configuring pre-commit

## Problem

You would like to ensure that “housekeeping” tasks related to your codebase, such as code formatting (see Concept [48](#9783111334578_011385.xhtml_b_9783111334608-058)), are *actually* performed.

## Context

When working with a version control system such as git, you would like to identify fundamental problems with the code *before* committing the changes to the repository. Accordingly, the idea is to do all of this in an automated way before actually committing, i. e., the changes.

## Solution

Use the pre-commit package[¹](#footnotes.xhtml_fn_150) for managing and maintaining multilingual pre-commit hooks.

As a first step, we will install the pre-commit package using the

![](graphic/converted/b_9783111334608-059_fig_001.jpg)

command. To tell pre-commit what actions to take before committing, we need to create a configuration file called *.pre-commit-config.yaml* in your repository’s root directory. This can be used to point to public repositories. If you are looking for a formatter for Python code, the configuration file could contain the contents shown in code section [49.1](#9783111334578_011557.xhtml_b_9783111334608-059_fig_001).

![](graphic/converted/b_9783111334608-059_fig_002.jpg)

Listing 49.1  Example *.pre-commit-config.yaml* file for formatting Python code.

To install the git hook script, we need to run the command

![](graphic/converted/b_9783111334608-059_fig_003.jpg)

which is confirmed by the message *pre-commit installed at .git\hooks\pre-commit* on the command line. With this setup, pre-commit will automatically run every time you commit to the repository.

To run pre-commit exclusively on a file (such as the previously used unformatted Python file from Concept [48](#9783111334578_011385.xhtml_b_9783111334608-058)), use the command

![](graphic/converted/b_9783111334608-059_fig_004.jpg)

As this file does not meet the requirements of the formatting options defined in the config file, there will be some “Failed” messages in the console (see [Figure 49.1](#9783111334578_011557.xhtml_b_9783111334608-059_fig_002)).

![](graphic/converted/b_9783111334608-059_fig_005.jpg)

Figure 49.1 Report generated by pre-commit after running it against a file *not* meeting the defined formatting requirements.

Running the same command again, will result in an overall “Passed” response (see [Figure 49.2](#9783111334578_011557.xhtml_b_9783111334608-059_fig_003)), as the detected deviations are taken care of to conform to the best practices and conventions provided by the code formatting tools passed to pre-commit via the *.pre-commit-config.yaml* file.

![](graphic/converted/b_9783111334608-059_fig_006.jpg)

Figure 49.2 Report generated by pre-commit after the second pass against a file that meets the defined formatting requirements after the second run.

## Discussion

What is the purpose of pre-commit? The main idea is to catch perceived “errors”, inconsistencies and deviations from generally accepted best practices before you ever commit changes to your repository (see Concept [6](#9783111334578_002604.xhtml_b_9783111334608-008)). Therefore, the pre-commit hook is leveraged. In general, Git hooks are scripts that run automatically whenever a particular event occurs in a Git repository. They allow you to customize Git’s internal behavior and trigger customizable actions at key points in the development lifecycle. They are stored in the hidden *.git* folder inside the main project folder.

This introduced pre-commit for formatting Python code, but pre-commit works for any programming language. Fortunately, there is already a list of typical pre-commit actions to choose from, such as trimming trailing whitespace to fix the end of a file. A comprehensive list of supported hooks can be found online.[²](#footnotes.xhtml_fn_151) If you are missing an action, new hooks can be created from a git repository that is either an installable package or exposes an executable. Therefore, the repository must to contain a *.pre-commit-hooks.yaml* file.[³](#footnotes.xhtml_fn_152)

To switch off pre-commit, run ![](graphic/converted/b_9783111334608-059_ineq_001.jpg).

## Further reading

More information is available at [https://pre-commit.com/](https://pre-commit.com/).

# 50 Building standalone solutions via PyQt

## Problem

You want to work with, i. e., visualize and analyze data within a standalone desktop application with a modern Graphical User Interface (GUI).

## Context

So far, we have been mostly working at the script level for reading, analyzing, and displaying scientific data. This might be sufficient for more proficient users, but it limits the application’s accessibility to a wider audience.

## Solution

Use the PyQt5-package[¹](#footnotes.xhtml_fn_153) to access Python bindings for the Qt cross-platform C++ libraries. They implement high-level Application Programming Interfaces (APIs) for accessing many aspects of modern desktop and mobile systems. PyQt5 provides all of the elements required to build an attractive GUI. Since we intend to visualize the captured experimental data using plotly (read more about generating interactive plots in Concept [33](#9783111334578_008143.xhtml_b_9783111334608-040)), we additionally need to install the PyQtWebEngine package.[²](#footnotes.xhtml_fn_154)

For working with PyQt5 some experience with Object Oriented Programming (OOP) is certainly beneficial. Here we use the file *main.py* to call our custom window which inherits from the *QMainWindow* class as shown in code section [50.1](#9783111334578_011786.xhtml_b_9783111334608-060_fig_001).

![](graphic/converted/b_9783111334608-060_fig_001.jpg)

Listing 50.1  Main file for starting the PyQt5 GUI.

The actual functionality, i. e., and its implementation is defined in the *MainWindow.py* file shown in code section [50.2](#9783111334578_011786.xhtml_b_9783111334608-060_fig_002). It defines the size of the window and the title text, as well as the type and positioning of the individual *widgets*. We would like to have an area to display the intended plots, a list of the displayed sample files, a button and a drop-down list to set the plot type. The button serves to toggle between showing experimental raw data, i. e., “curves” and the corresponding extracted characteristics.[³](#footnotes.xhtml_fn_155)

![](graphic/converted/b_9783111334608-060_fig_002.jpg)

Listing 50.2  Implementation of the intended functionality of the PyQt5 GUI.

A screenshot of the resulting GUI is shown in [Figure 50.1](#9783111334578_011786.xhtml_b_9783111334608-060_fig_003).

![](graphic/converted/b_9783111334608-060_fig_003.jpg)

Figure 50.1 Screenshot of the GUI created to visualize heat flow calorimetry data using PyQt5.

## Discussion

An application such as the above standalone GUI based on PyQt5 is where “it all comes together”. Alternatively, you can create and share web applications (see Concept [47](#9783111334578_011103.xhtml_b_9783111334608-056)) to easily distribute your work. Regardless of the type of application chosen, an overarching application will combine many of the previously introduced concepts, from managing the corresponding code with version control, extracting data from experimental results files, packaging these helper packages into your own custom packages, and identifying appropriate visualization methods.

Although a more recent version of PyQt is available at the time of writing,[⁴](#footnotes.xhtml_fn_156) the code example shown above uses PyQt5 as this is part of the used Anaconda distribution.

To convert a PyQt5-GUI application into a true standalone solution, additional Python-packages are available, such as pyinstaller[⁵](#footnotes.xhtml_fn_157) or auto-py-to-exe,[⁶](#footnotes.xhtml_fn_158) which builds on top of the latter.

## Further reading

A complete tutorial on creating GUI applications with Python is available online.[⁷](#footnotes.xhtml_fn_159)

# Concluding remarks

At a high level, natural scientific research and development is a highly collaborative effort, probably more so than ever before. This is especially true in an industrial setting where numerous stakeholders need to be involved.

As a simplified example, consider a system with two design variables *x*[1] and *x*[2], and an objective called *response* (see [Figure 6](#chapter-010.xhtml_b_9783111334608-061_fig_001)). Real-world systems are certainly more complex, but the idea remains the same for higher-dimensional problems.

From a pure *data* perspective (some of) the role’s responsibilities are clearly defined. Researchers “set the space” of *where* to look for and *what* to look for. This defines, e. g., which materials should be used to meet a particular performance criterion, but also which methods should be used for quantification.

![](graphic/converted/b_9783111334608-061_fig_001.jpg)

Figure 6 Experimental *response* data collected by scientists and technicians within a design space opened up by the design variables being studied *x*[1] and *x*[2].

Next, researchers build a model (either more traditionally in their heads or based on data science methods) to get a broader understanding of the relationships within a studied *system*. This corresponds to generating a theoretical hyperplane in agreement with the so far collected experimental evidence as sketched in [Figure 7](#chapter-010.xhtml_b_9783111334608-061_fig_002). Scientists feel they have *understood* a system when they can predict system behavior from limited experimental evidence. A typical question at this stage might be: *What happens to the response if I increase* *x*[1]*?*

![](graphic/converted/b_9783111334608-061_fig_002.jpg)

Figure 7 Modeling existing experimental data to obtain an overall picture of the influence of design space components or conditions on the measured result.

The next hurdle to making a product available to a wider customer base may be regulatory constraints. Due to the increasing awareness and importance of environmental and safety concerns, some components may not be suitable for widespread use in customer applications, even if they offer excellent performance from a technical point of view. Therefore, the introduction of regulatory aspects will crop the accessible design space as shown in [Figure 8](#chapter-010.xhtml_b_9783111334608-061_fig_003).

![](graphic/converted/b_9783111334608-061_fig_003.jpg)

Figure 8 A fraction of possible options are discarded (light grey circles) for regulatory reasons.

The same principle of “cropping design space” also applies to incorporating additional technical and/or commercial constraints. For example, a certain design space may have to be omitted for legal reasons, or a certain upper cost limit should not be exceeded. Market segmentation also plays an important role. As many products come in a *basic*, *medium* and *premium* version with appropriate price tags, these should be reflected in the technical capabilities. All in all, this leads to further restrictions of the eligible design space for a certain product (see [Figure 9](#chapter-010.xhtml_b_9783111334608-061_fig_004)).

![](graphic/converted/b_9783111334608-061_fig_004.jpg)

Figure 9 A fraction of possible options being discarded for commercial reasons. The final design space is indicated by red circles.

If the “surviving” options do not fit any additional constraints, there is nothing left to do but loose some of the constraints taken so far or find a clever way to identify additional points on the experimental hyperplane.[¹](#footnotes.xhtml_fn_160)

Given your creativity and knowledge in the respective field of research and equipped with the tools described in the previous chapters you will be prepared for a new quality of your day-to-day work in advancing your science to new heights.

# Subject Index

#### _

*   *__init__.py* [1](#9783111334578_004044.xhtml_it_b_9783111334608-015_index-term_003)

#### 0

*   *.tar.gz* [1](#9783111334578_004044.xhtml_it_b_9783111334608-015_index-term_005)
*   *.whl* [1](#9783111334578_004044.xhtml_it_b_9783111334608-015_index-term_004)
*   *.yml*-file 
    *   import [1](#9783111334578_003721.xhtml_it_d65616e3633)
    *   save [1](#9783111334578_003721.xhtml_it_d65616e3614)

#### A

*   admin [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_009)
*   Anaconda [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_002), [2](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_004), [3](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_006), [4](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_003), [5](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_005), [6](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_006)
*   Anaconda Navigator [1](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_002), [2](#9783111334578_003721.xhtml_it_b_9783111334608-013_index-term_004)
*   Anaconda Prompt [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_005), [2](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_004), [3](#9783111334578_002111.xhtml_it_b_9783111334608-005_index-term_002), [4](#9783111334578_003520.xhtml_it_b_9783111334608-012_index-term_002), [5](#9783111334578_003721.xhtml_it_b_9783111334608-013_index-term_003)
*   anker point [1](#9783111334578_009858.xhtml_it_b_9783111334608-050_index-term_004)
*   a poor man’s database [1](#9783111334578_003873.xhtml_it_b_9783111334608-014_index-term_001)
*   auto-py-to-exe [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_008)

#### B

*   bat [1](#9783111334578_009490.xhtml_it_b_9783111334608-048_index-term_003)
*   batch-script [1](#9783111334578_009490.xhtml_it_b_9783111334608-048_index-term_002), [2](#9783111334578_009643.xhtml_it_b_9783111334608-049_index-term_002)
*   black [1](#9783111334578_011385.xhtml_it_b_9783111334608-058_index-term_001)
*   bootstrapping [1](#9783111334578_009858.xhtml_it_b_9783111334608-050_index-term_003)
*   bump rule [1](#9783111334578_010851.xhtml_it_b_9783111334608-055_index-term_001)

#### C

*   capturing groups [1](#footnotes.xhtml_it_b_9783111334608-026_index-term_004)
*   causal analysis [1](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_008)
*   causal graph [1](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_004), [2](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_005), [3](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_007)
*   causal inference [1](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_003), [2](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_006)
*   causality [1](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_001)
*   cause and effect [1](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_003)
*   cheat sheet 
    *   conda [1](#9783111334578_001831.xhtml_it_d65616e1165)
*   ChernoffFace [1](#9783111334578_008518.xhtml_it_b_9783111334608-042_index-term_001)
*   class [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_005)
*   code styling [1](#dedication.xhtml_it_b_9783111334608_index-term_007)
*   coding 
    *   name [1](#footnotes.xhtml_it_d65616e3047)
*   collaboration [1](#9783111334578_002292.xhtml_it_b_9783111334608-006_index-term_002)
*   collectivity [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_007)
*   conda [1](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_009)
*   configuration files [1](#9783111334578_004457.xhtml_it_b_9783111334608-017_index-term_001)
*   consistency [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_006)
*   constraints [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_001)
*   convert [1](#9783111334578_009313.xhtml_it_b_9783111334608-047_index-term_003)

#### D

*   dependency management [1](#9783111334578_003520.xhtml_it_b_9783111334608-012_index-term_001)
*   design space [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_008)
*   dexpy [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_003), [2](#9783111334578_006947.xhtml_it_b_9783111334608-032_index-term_001)
*   dialect [1](#9783111334578_006313.xhtml_it_b_9783111334608-028_index-term_003)
*   digital twin [1](#dedication.xhtml_it_b_9783111334608_index-term_006)
*   distance metrics [1](#9783111334578_006947.xhtml_it_b_9783111334608-032_index-term_002)
*   distribution [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_003)
*   docx [1](#9783111334578_005236.xhtml_it_b_9783111334608-022_index-term_005)
*   docx2python [1](#9783111334578_005236.xhtml_it_b_9783111334608-022_index-term_006)
*   docx2txt [1](#9783111334578_005236.xhtml_it_b_9783111334608-022_index-term_004)
*   DoEgen [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_007)
*   doepy [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_008)
*   domain knowledge [1](#9783111334578_006947.xhtml_it_b_9783111334608-032_index-term_004)
*   dowhy [1](#9783111334578_010406.xhtml_it_b_9783111334608-052_index-term_002)
*   DRY [1](#9783111334578_004302.xhtml_it_b_9783111334608-016_index-term_001)

#### E

*   ElementTree [1](#9783111334578_005236.xhtml_it_b_9783111334608-022_index-term_003)
*   equality constraint [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_006)

#### F

*   feature engineering [1](#9783111334578_008728.xhtml_it_b_9783111334608-044_index-term_004)
*   feature selection [1](#9783111334578_008728.xhtml_it_b_9783111334608-044_index-term_003)
*   filed-based [1](#9783111334578_007133.xhtml_it_b_9783111334608-034_index-term_001)
*   flat [1](#9783111334578_006133.xhtml_it_b_9783111334608-027_index-term_004)
*   flat table [1](#9783111334578_006133.xhtml_it_b_9783111334608-027_index-term_003)
*   folder 
    *   navigation [1](#9783111334578_003873.xhtml_it_d65616e3794)
*   folder structure [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_009)
*   formulation [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_002), [2](#9783111334578_006947.xhtml_it_b_9783111334608-032_index-term_003)

#### G

*   gallery [1](#9783111334578_007624.xhtml_it_b_9783111334608-037_index-term_002), [2](#9783111334578_007770.xhtml_it_b_9783111334608-038_index-term_002), [3](#9783111334578_007988.xhtml_it_b_9783111334608-039_index-term_004), [4](#9783111334578_008143.xhtml_it_b_9783111334608-040_index-term_002), [5](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_007)
    *   matplotlib [1](#9783111334578_007624.xhtml_it_d65616e9089), [2](#9783111334578_007770.xhtml_it_d65616e9364)
    *   plotly [1](#9783111334578_008143.xhtml_it_d65616e9809), [2](#9783111334578_008296.xhtml_it_d65616e10150)
    *   seaborn [1](#9783111334578_007988.xhtml_it_d65616e9594)
*   genetic programming [1](#9783111334578_008891.xhtml_it_b_9783111334608-045_index-term_002)
*   GitHub [1](#9783111334578_002292.xhtml_it_b_9783111334608-006_index-term_003), [2](#9783111334578_002604.xhtml_it_b_9783111334608-008_index-term_002)
*   GitHub Desktop [1](#9783111334578_002604.xhtml_it_b_9783111334608-008_index-term_003), [2](#9783111334578_002829.xhtml_it_b_9783111334608-009_index-term_003)
*   GitLab [1](#9783111334578_002292.xhtml_it_b_9783111334608-006_index-term_004)
*   gplearn [1](#9783111334578_008891.xhtml_it_b_9783111334608-045_index-term_001)

#### H

*   helpers [1](#9783111334578_004302.xhtml_it_b_9783111334608-016_index-term_003)
*   hook [1](#9783111334578_011557.xhtml_it_b_9783111334608-059_index-term_004)

#### I

*   inequality constraints [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_005)
*   input [1](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_001), [2](#9783111334578_008728.xhtml_it_b_9783111334608-044_index-term_001)
*   interaction [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_002)
*   iterative [1](#9783111334578_009104.xhtml_it_b_9783111334608-046_index-term_002)

#### J

*   jupyter notebook [1](#9783111334578_009313.xhtml_it_b_9783111334608-047_index-term_002)
*   juypter notebook [1](#9783111334578_009313.xhtml_it_b_9783111334608-047_index-term_004)
    *   convert [1](#9783111334578_009313.xhtml_it_d65616e11512)

#### L

*   ladder studies [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_001)
*   licence [1](#9783111334578_002410.xhtml_it_b_9783111334608-007_index-term_007)
*   lmfit [1](#9783111334578_007343.xhtml_it_b_9783111334608-035_index-term_002)
*   local installation [1](#9783111334578_007343.xhtml_it_b_9783111334608-035_index-term_003)
*   long-data format [1](#9783111334578_007988.xhtml_it_b_9783111334608-039_index-term_002)
*   long format [1](#9783111334578_007988.xhtml_it_b_9783111334608-039_index-term_003)

#### M

*   major [1](#9783111334578_010851.xhtml_it_b_9783111334608-055_index-term_002)
*   Markdown [1](#9783111334578_002829.xhtml_it_b_9783111334608-009_index-term_001), [2](#9783111334578_002829.xhtml_it_b_9783111334608-009_index-term_002)
*   matplotlib [1](#9783111334578_007624.xhtml_it_b_9783111334608-037_index-term_001)
*   minor [1](#9783111334578_010851.xhtml_it_b_9783111334608-055_index-term_003)
*   mplstyle [1](#9783111334578_007770.xhtml_it_b_9783111334608-038_index-term_001)
*   mpltern [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_004)
*   multiobjective optimization [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_004)

#### N

*   named capturing groups [1](#footnotes.xhtml_it_b_9783111334608-026_index-term_003)
*   navigation 
    *   folder [1](#9783111334578_003873.xhtml_it_d65616e3800)
*   notebook [1](#9783111334578_009313.xhtml_it_b_9783111334608-047_index-term_001)

#### O

*   objective space [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_009)
*   object oriented [1](#9783111334578_004302.xhtml_it_b_9783111334608-016_index-term_004), [2](#9783111334578_004883.xhtml_it_b_9783111334608-020_index-term_003)
*   Object Oriented Programming (OOP) [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_004)
*   observation [1](#9783111334578_009858.xhtml_it_b_9783111334608-050_index-term_002)
*   optimal [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_003)
*   optimization [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_002)
*   optimum 
    *   change [1](#9783111334578_003104.xhtml_it_d65616e2713)
*   organized folder structure [1](#9783111334578_006534.xhtml_it_b_9783111334608-030_index-term_001)
*   origin [1](#9783111334578_002604.xhtml_it_b_9783111334608-008_index-term_005)
*   output [1](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_002), [2](#9783111334578_008728.xhtml_it_b_9783111334608-044_index-term_002)

#### P

*   package [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_001)
*   pandas [1](#9783111334578_004883.xhtml_it_b_9783111334608-020_index-term_002), [2](#9783111334578_005063.xhtml_it_b_9783111334608-021_index-term_002), [3](#9783111334578_005801.xhtml_it_b_9783111334608-025_index-term_002)
*   parallel_coordinates [1](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_005)
*   patch [1](#9783111334578_010851.xhtml_it_b_9783111334608-055_index-term_004)
*   pathlib [1](#9783111334578_003873.xhtml_it_b_9783111334608-014_index-term_002), [2](#9783111334578_003873.xhtml_it_b_9783111334608-014_index-term_003)
*   pattern [1](#9783111334578_005963.xhtml_it_b_9783111334608-026_index-term_002), [2](#9783111334578_005963.xhtml_it_b_9783111334608-026_index-term_005)
*   pd.concat [1](#9783111334578_005801.xhtml_it_b_9783111334608-025_index-term_003)
*   PEP8 [1](#9783111334578_011385.xhtml_it_b_9783111334608-058_index-term_002)
*   personally opinionated [1](#chapter-002.xhtml_it_b_9783111334608-002_index-term_001)
*   pickle [1](#9783111334578_009104.xhtml_it_b_9783111334608-046_index-term_001)
*   pikepdf [1](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_008)
*   pip 
    *   list [1](#9783111334578_001831.xhtml_it_d65616e1001)
*   pip install 
    *   local [1](#9783111334578_007343.xhtml_it_d65616e8733)
*   pip list [1](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_006)
*   plotly [1](#9783111334578_008143.xhtml_it_b_9783111334608-040_index-term_001), [2](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_004)
*   poetry [1](#9783111334578_004044.xhtml_it_b_9783111334608-015_index-term_001), [2](#9783111334578_010704.xhtml_it_b_9783111334608-054_index-term_001)
*   poetry add [1](#9783111334578_003520.xhtml_it_b_9783111334608-012_index-term_003)
*   posterior analysis [1](#9783111334578_006133.xhtml_it_b_9783111334608-027_index-term_002)
*   pre-commit [1](#9783111334578_011557.xhtml_it_b_9783111334608-059_index-term_001), [2](#9783111334578_011557.xhtml_it_b_9783111334608-059_index-term_002)
*   predictions [1](#chapter-007.xhtml_it_b_9783111334608-043_index-term_001)
*   private repositories [1](#9783111334578_010851.xhtml_it_b_9783111334608-055_index-term_005)
*   productivity [1](#9783111334578_002292.xhtml_it_b_9783111334608-006_index-term_001)
*   Prompt [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_007)
*   proxy [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_008)
*   PyCharm [1](#9783111334578_002111.xhtml_it_b_9783111334608-005_index-term_005)
*   pyinstaller [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_007)
*   pymoo [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_003)
*   PyMuPDF [1](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_007)
*   pyomo [1](#9783111334578_010135.xhtml_it_b_9783111334608-051_index-term_007)
*   PyPDF2 [1](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_002), [2](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_005)
*   pyproject.toml [1](#9783111334578_004044.xhtml_it_b_9783111334608-015_index-term_002)
*   PyQt5 [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_002)
*   PyQtWebEngine [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_003)
*   pytest [1](#9783111334578_004606.xhtml_it_b_9783111334608-018_index-term_001)
    *   parametrize [1](#9783111334578_004606.xhtml_it_d65616e4866)
*   python-docx [1](#9783111334578_005236.xhtml_it_b_9783111334608-022_index-term_001), [2](#9783111334578_005465.xhtml_it_b_9783111334608-023_index-term_001)

#### R

*   re [1](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_006), [2](#9783111334578_005963.xhtml_it_b_9783111334608-026_index-term_001)
*   read_csv [1](#9783111334578_005063.xhtml_it_b_9783111334608-021_index-term_001)
*   read_excel [1](#9783111334578_004883.xhtml_it_b_9783111334608-020_index-term_001)
*   read_method [1](#9783111334578_005801.xhtml_it_b_9783111334608-025_index-term_001)
*   README [1](#9783111334578_002410.xhtml_it_b_9783111334608-007_index-term_003), [2](#9783111334578_002410.xhtml_it_b_9783111334608-007_index-term_006)
*   regex [1](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_004)
*   regular expressions [1](#dedication.xhtml_it_b_9783111334608_index-term_005), [2](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_003)
*   remote [1](#9783111334578_002604.xhtml_it_b_9783111334608-008_index-term_004)
*   repo 
    *   private [1](#9783111334578_002410.xhtml_it_d65616e1703)
    *   public [1](#9783111334578_002410.xhtml_it_d65616e1712)
*   repository [1](#9783111334578_002410.xhtml_it_b_9783111334608-007_index-term_004)

#### S

*   science data [1](#9783111334578_009858.xhtml_it_b_9783111334608-050_index-term_001)
*   science dataists [1](#dedication.xhtml_it_b_9783111334608_index-term_001)
*   SciencePlots [1](#9783111334578_007770.xhtml_it_b_9783111334608-038_index-term_004)
*   scipy [1](#9783111334578_007343.xhtml_it_b_9783111334608-035_index-term_001)
*   script [1](#9783111334578_011786.xhtml_it_b_9783111334608-060_index-term_001)
*   seaborn [1](#9783111334578_007988.xhtml_it_b_9783111334608-039_index-term_001), [2](#9783111334578_008296.xhtml_it_b_9783111334608-041_index-term_006)
*   service analytics [1](#9783111334578_005622.xhtml_it_b_9783111334608-024_index-term_001)
*   speaking names [1](#9783111334578_006534.xhtml_it_b_9783111334608-030_index-term_002)
*   SQLAlchemy [1](#9783111334578_006313.xhtml_it_b_9783111334608-028_index-term_002), [2](#9783111334578_006313.xhtml_it_b_9783111334608-028_index-term_004)
*   sqlite3 [1](#9783111334578_006313.xhtml_it_b_9783111334608-028_index-term_001)
*   streamlit [1](#9783111334578_009643.xhtml_it_b_9783111334608-049_index-term_001), [2](#9783111334578_011103.xhtml_it_b_9783111334608-056_index-term_001)
*   Streamlit Community Cloud [1](#9783111334578_011103.xhtml_it_b_9783111334608-056_index-term_002)
*   supported hooks [1](#9783111334578_011557.xhtml_it_b_9783111334608-059_index-term_003)
*   symbolic regression [1](#9783111334578_008891.xhtml_it_b_9783111334608-045_index-term_003)
*   system [1](#chapter-010.xhtml_it_b_9783111334608-061_index-term_001)

#### T

*   table [1](#9783111334578_006133.xhtml_it_b_9783111334608-027_index-term_001)
*   tainstcalorimetry [1](#9783111334578_007133.xhtml_it_b_9783111334608-034_index-term_002)
*   target 
    *   change [1](#9783111334578_003104.xhtml_it_d65616e2719)
*   ternary diagram [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_006)
*   ternary phase diagram [1](#9783111334578_006685.xhtml_it_b_9783111334608-031_index-term_005)
*   testing [1](#dedication.xhtml_it_b_9783111334608_index-term_004)
*   tests [1](#dedication.xhtml_it_b_9783111334608_index-term_003)
*   toml [1](#dedication.xhtml_it_b_9783111334608_index-term_002), [2](#9783111334578_010704.xhtml_it_b_9783111334608-054_index-term_002)
*   tomli [1](#9783111334578_004457.xhtml_it_b_9783111334608-017_index-term_002)
*   tomli-w [1](#9783111334578_004457.xhtml_it_b_9783111334608-017_index-term_004)
*   tomllib [1](#9783111334578_004457.xhtml_it_b_9783111334608-017_index-term_003)
*   troubleshooting [1](#9783111334578_001716.xhtml_it_b_9783111334608-003_index-term_008)

#### U

*   unique identification [1](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_010)
*   utils [1](#9783111334578_004302.xhtml_it_b_9783111334608-016_index-term_002)

#### V

*   version control [1](#9783111334578_002604.xhtml_it_b_9783111334608-008_index-term_001), [2](#9783111334578_003721.xhtml_it_b_9783111334608-013_index-term_002)
*   version control system [1](#9783111334578_002410.xhtml_it_b_9783111334608-007_index-term_005)
*   virtual environment [1](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_001), [2](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_008), [3](#9783111334578_002111.xhtml_it_b_9783111334608-005_index-term_001), [4](#9783111334578_002111.xhtml_it_b_9783111334608-005_index-term_003), [5](#9783111334578_003104.xhtml_it_b_9783111334608-010_index-term_001), [6](#9783111334578_003721.xhtml_it_b_9783111334608-013_index-term_001)
*   Visual Studio Code (VS Code) [1](#9783111334578_002111.xhtml_it_b_9783111334608-005_index-term_004)
*   voila [1](#9783111334578_009490.xhtml_it_b_9783111334608-048_index-term_001)

#### W

*   web scraping [1](#9783111334578_005801.xhtml_it_b_9783111334608-025_index-term_004), [2](#9783111334578_005801.xhtml_it_b_9783111334608-025_index-term_005)

#### Y

*   yml [1](#9783111334578_001831.xhtml_it_b_9783111334608-004_index-term_011)

#### Z

*   zipfile [1](#9783111334578_005236.xhtml_it_b_9783111334608-022_index-term_002)

## Notes