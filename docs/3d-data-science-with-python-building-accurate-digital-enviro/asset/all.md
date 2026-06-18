![](assets/ER_cover.png)

![](assets/ER_cover.png)

# 3D Data Science with Python

by Florent Poux

Copyright © 2025 Florent Poux. All rights reserved.

Printed in the United States of America.

Published by O’Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472.

O’Reilly books may be purchased for educational, business, or sales promotional use. Online editions are also available for most titles ([http://oreilly.com](http://oreilly.com)). For more information, contact our corporate/institutional sales department: 800-998-9938 or *corporate@oreilly.com*.

*   Aquisitions Editor: Aaron Black
*   Development Editor: Jill Leonard
*   Production Editor: Elizabeth Faerm
*   Copyeditor: TO COME
*   Proofreader: TO COME
*   Indexer: TO COME
*   Interior Designer: David Futato
*   Cover Designer: Karen Montgomery
*   Illustrator: Kate Dullea

*   February 2025: First Edition

# Revision History for the Early Release

*   2024-10-28: First Release

See [http://oreilly.com/catalog/errata.csp?isbn=9781098161330](http://oreilly.com/catalog/errata.csp?isbn=9781098161330) for release details.

The O’Reilly logo is a registered trademark of O’Reilly Media, Inc. *3D Data Science with Python*, the cover image, and related trade dress are trademarks of O’Reilly Media, Inc.

The views expressed in this work are those of the author and do not represent the publisher’s views. While the publisher and the author have used good faith efforts to ensure that the information and instructions contained in this work are accurate, the publisher and the author disclaim all responsibility for errors or omissions, including without limitation responsibility for damages resulting from the use of or reliance on this work. Use of the information and instructions contained in this work is at your own risk. If any code samples or other technology this work contains or describes is subject to open source licenses or the intellectual property rights of others, it is your responsibility to ensure that your use thereof complies with such licenses and/or rights.

978-1-098-16127-9

[LSI]

# Brief Table of Contents (*Not Yet Final*)

Chapter 1: Introduction to 3D Data Science (available)

Chapter 2: Essentials of 3D Data Science (available)

*Chapter 3: 3D Python and Data Setup* (unavailable)

*Chapter 4: 3D Data Representation and Structuration* (unavailable)

*Chapter 5: Multi-Modal 3D Viewer Implementation* (unavailable)

*Chapter 6: Point Cloud Data Engineering* (unavailable)

*Chapter 7: End-to-End Feature Extraction* (unavailable)

*Chapter 8: 3D Data Analysis* (unavailable)

*Chapter 9: 3D Scene Diagnosis for Immersive Simulations* (unavailable)

*Chapter 10: 3D Modelling Advanced Techniques* (unavailable)

*Chapter 11: Aerial LiDAR 3D Building Modeling* (unavailable)

*Chapter 12: 3D Segmentation and Clustering* (unavailable)

*Chapter 13: Unsupervised Segmentation with Foundation Models* (unavailable)

*Chapter 14: Artificial Intelligence for 3D Workflows* (unavailable)

*Chapter 15: 3D Deep Learning with PyTorch* (unavailable)

*Chapter 16: PointNet for Object Classification* (unavailable)

*Chapter 17: 3D GenAI, and Spatial AI Cognition: Summary and Perspectives* (unavailable)

# Preface

The physical world we live in is grounded in three dimensions. With new technologies, we can digitize or emulate its geometry, which opens up marvelous spatial playgrounds. From medical scans used to create detailed visualizations of internal organs to self-driving cars, where 3D data is used to create detailed road network maps, 3D digital assets are becoming the backbone of critical decisions.

This book, *3D Data Science with Python,* stands out with its hands-on approach. It actively involves you by sharing the ideas, tools, and methods to unlock the power of spatial AI.

But why not exclusively depend on Computer Vision and Computer Graphics?

Why are traditional non-3D data science methods inadequate for effectively handling 3D data?

These initial questions beautifully trigger how we approach 3D data science in our Modern World. Come with me as I take you on a journey that will change the way you think about and deal with complicated, three-dimensional data. Be wary, though, because it’s difficult to stop analyzing everything that your senses (sight, sound, and touch) bring back to you after reading.

It begins with a first practical perspective: 3D Data Science is the pinnacle of mathematical excellence, computational rigor, and 3D data expertise. Combined, these fields create a new branch of data science with wide-ranging applications (see below) integrated into the most advanced workflows, ensuring you stay relevant and connected to the forefront of modern technology.

###### Note

Here are some key applications from six domains where it’s making a significant impact:

*   Prosthetics (Healthcare and Medicine): Designing custom prosthetics that fit seamlessly with the patient’s anatomy.

*   Product Design (Manufacturing and Engineering): Creating and testing product prototypes virtually before physical production.

*   Heritage Preservation (Architecture and Urban Planning): Digitizing historic sites to preserve their cultural heritage and facilitate restoration.

*   Autonomous Vehicles (Robotics and Automation): Enabling cars to perceive, map, and navigate their surroundings.

*   Immersive Reality (Entertainment and Gaming): Designing virtual worlds that users can interact with in real-time (Games, virtual reality, augmented reality, mixed reality).

*   Geospatial Analysis (Earth Science and Environmental Monitoring): Studying the Earth’s surface and natural resources using 3D data from satellites, drones, or laser scanners.

# Who Should Read This Book?

This book is a practical reference for data scientists, engineers, and anyone curious about working with 3D data. It assumes very little: it will work beautifully, even without any understanding of Python programming and little familiarity with fundamental data science concepts. Moreover, no prior experience with 3D Data Processing is necessary. I will guide you through the essential libraries and techniques step-by-step, ensuring that you can apply the knowledge to real-world scenarios and challenges, in a 0 to 1 fashion.

# What Will You Learn?

In this book, dive deep into 3D Data Science with Python: Building 3D Workflows and wielding Python to implement your solutions. You will learn:

*   The core concepts and representations of 3D data (meshes, point clouds, voxels, CAD);

*   How to load, manipulate, and visualize 3D data using powerful Python libraries;

*   Advanced techniques for 3D pattern recognition (supervised and unsupervised);

*   How to generate 3D Datasets and leverage 3D Automated Modeling Workflows;

*   Practical applications of 3D data science in areas like computer vision / graphics; geospatial intelligence, scientific computing, robotics, and autonomous driving;

*   How to build Spatial AI solutions (perception and reasoning) through real-world projects.

# Why This Book?

“Why this book?” may have been the first question I asked myself. Why should I write a book on this topic?

Well, if you have your eyes on these lines, there is no doubt that you still value human knowledge input in the age of AI and generative AI. And this is the core of my motivation. I want to ensure that we perfectly understand what we wield. Future 3D systems should build onto a sound code base layer and be implemented with as little bias as possible. But most importantly, I want this book to trigger your creativity and ability to innovate in a space where opportunities open every week.

The challenge, of course, is that the field of 3D data science is rapidly evolving, with new tools and techniques constantly emerging. These build upon a fundamental backbone, which has a transformative power when it comes to designing new solutions. Where I’m able to, I provide links and references within the book that will give the most current information.

It is my goal to provide you with the most comprehensive and practical guide to navigating this exciting landscape. With its focus on Python, you’ll be able to tackle a broad range of 3D data problems for many years to come.

# A Word from the Author

Confession time: my journey into 3D data science began not with mind-blowing algorithms but with mud-caked boots. I was a land surveyor, meticulously translating the real world into digital plans, one point at a time. Every day felt like a rerun episode on TV—the thrill of discovery was long gone, replaced by a sense of repetitive routine. It was in this mundane setting that I had my first encounter with the potential of 3D data science.

I remember precisely one evening: I was alone in the office, staring at a .csv file of 2587 lines, each holding records of a specific data point surveyed on site. I had to deliver the topographic map the next day. I felt this stressful rush of not knowing how I would be able to find the will and time to do it. Going through these monotonous data points, I had my spark moment: “Couldn’t this be automated?” That question, fueled by a late-night cup of coffee, changed everything. It sent me down a rabbit hole of research, leading me to the world of 3D data science.

The learning curve was steep—steeper than the hills I climb every time I hop on my bike in my favorite locations in the Pyrenees. Textbooks became my bible, and online forums my lifeline. The transition from a blue-collar job to a Ph.D. program was a wild ride but fueled by a newfound passion. After years of research, a postdoc, and even becoming a professor—the journey unfolded one exciting discovery after another.

But my passion wasn’t confined to academia. I craved to see these tools put to real-world use, so I ventured into the industry, helping top companies leverage 3D data for innovation. Witnessing the impact—from optimizing factory layouts to designing life-saving medical implants—was truly inspiring.

Today, as the Director of an Academy, I dedicate my time to empowering professionals with the magic of 3D data science. And guess what? The most rewarding part isn’t seeing them ace a project but rather witnessing that spark of 3D creativity ignite in their eyes—the same spark I felt when I first dared to ask, “Can this be automated?”

This book is for you, the curious mind who wants to break free from routine and unlock the potential of 3D data. Remember, groundbreaking discoveries often begin with a simple question. Are you ready to ask yours?

# Navigating this Book

This book was created to help you acquire all the knowledge needed to become a 3D expert or specialize in certain areas, depending on your goals. Throughout my experience in the 3D space, I have identified several profiles that work within different yet complementary boundaries.

The book is structured to cater to different learning styles, with theoretical explanations, practical examples, and hands-on exercises. It ensures that you can learn at your own pace and in the way that best suits you.

I recommend reading the book linearly, as the learning curve is aligned with the challenges addressed. Also, previous chapters are referenced as you go along the lines. Nevertheless, to ensure maximum flexibility, I have designed the book to permit you to grasp each chapter (or set of chapters) independently based on your profile choice, as shown below.

![Une image contenant texte, capture d’écran, nombre, Police Description générée automatiquement](assets/ch00_figure_1_1730138853970194.png)

###### Figure P-1\. The 3D Data Science Book Structure and Profile Matching.

As you can see from the book structure above, this book presents five tracks (3D Supervisor, 3D Engineer, 3D Analyst, 3D AI Specialist, 3D Visionary) that can be followed independently, or combined to form an ultimate combination (3D Expert), as shown in Figure P-1.

![A diagram of a computer program Description automatically generated with medium confidence](assets/ch00_figure_2_1730138853970230.png)

###### Figure P-2\. The Road to 3D Expertise through various profiles.

For the rest of this book, I will refer to these profiles as personas that you can unlock as you read (and practice!). Let me define these.

The 3D Supervisor

The 3D Supervisor oversees and manages a 3D data science team or project. He provides guidance, sets project priorities, and ensures the team meets its objectives. Additionally, he liaises with stakeholders and communicates project progress. Aside from being a great manager, he must clearly understand possible challenges and the profile to source to form a great team. They also have some basic understanding of Python programming for 3D Data Science.

The 3D Engineer

The 3D Engineer specializes in the technical aspects of working with 3D data. They are skilled in using software tools and programming languages to manipulate, process, and analyze 3D datasets. Their expertise is crucial in tasks like data acquisition, feature engineering, 3D reconstruction, and clearly establishing workflows. They are very versatile and can quickly adapt to many scenarios, but they do not specialize in 3D machine learning or software production.

The 3D Analyst

The 3D Analyst is focused on examining, modeling, and interpreting 3D data to extract meaningful insights. They use specialized software and analytical techniques to analyze spatial relationships, patterns, and structures within the 3D data. Their findings contribute to decision-making and problem-solving in various industries.

The 3D AI Specialist

The 3D AI Specialist is an expert in leveraging artificial intelligence techniques and algorithms tailored explicitly for 3D data applications. They profoundly understand AI and 3D data science, allowing them to develop and implement advanced AI models operating in three-dimensional space. Their expertise is crucial for 3D object recognition, scene understanding, and other complex cognitive tasks within a 3D context. They work on cutting-edge applications integrating AI capabilities with 3D data to achieve innovative solutions in various industries.

3D Visionary

The 3D Visionary is an individual with a deep understanding of the potential applications and innovations that can be achieved using 3D data science. They conceptualize and envision projects, often pushing the boundaries of what can be accomplished with three-dimensional information.

3D Expert

The 3D Expert is a highly skilled professional with comprehensive knowledge and experience in working with 3D Data Science. He is proficient in all the aspects mentioned above, including data acquisition techniques, software tools, analytical methods, and industry-specific applications. 3D Experts often serve as the go-to resources for the most complex 3D projects.

# Prerequisites

To be in the best conditions, you need:

*   A computer with Windows, MacOS, or Linux;

*   100 GB of free HDD (to download the data) and 16 GB of RAM (to be comfortable)

*   A Decent CPU (for performance) and a Nvidia GPU (Optional, but recommended)

*   To be ready for a transformative experience

# Code, Data, and Resources

Working with 3D Data means that we will rely heavily on visualization modules. While we can work remotely with access to computing servers, it is usually much more efficient for 3D innovation to work and design first-hand solutions locally, leveraging your local machine capabilities.

This means that we are going to rely on a local Python Setup accompanied by several well-known Open-Source Tools such as CloudCompare, MeshLab, Blender, or Meshroom. The ideal “Starter Pack” is laid out in Chapter 3, where I made sure to avoid any extra costs other than your computer, ideally equipped with a recent CUDA-enabled GPU (more on that later).

Regarding datasets, I am thrilled to provide everything necessary from my collection, which you will be free to use following the license guidelines (mostly open).

Finally, all the code is also given to you, either in a notebook (.ipynb) file format or as a Python Script (.py). It is also part of the reading lines to ensure maximum clarity, e.g.:

```
import numpy as np
x = np.array([1,2, 3])
```

All in all, this is a standalone experience with no extra dependencies other than the few Python libraries that we are going to use (less than 20), the Open-Source software mentioned, and code with data provided in the book.

Nevertheless, if you want to deepen your expertise, I also created several courses to complement the book at the [3D Geodata Academy](https://learngeodata.eu/).

At the start of each Chapter, all you have to do is download the chapter folder that contains everything necessary for hands-on learning with 3D Python.

# Acknowledgments

Embarking on this journey into 3D data science wouldn’t have been possible without the support of remarkable people. First, my genuine gratitude goes to my past and present students. Their curiosity, unwavering determination, and “aha!” moments fueled my passion for this field and made teaching an unending source of joy.

I want to give special thanks to my industry collaborators, who not only provided invaluable insights into real-world applications but also trusted me to be a partner in their innovative endeavors. Witnessing the impact of 3D data science in action was a truly humbling experience.

To my fellow researchers and professors, thank you for the stimulating discussions, shared knowledge, and unwavering support. Your expertise and camaraderie propelled me forward in my academic journey.

I also want to say how grateful I am to my family and friends for putting up with my late nights, enthusiastic rants about 3D point clouds, and unshakable faith in my ability to finish this project. Your love and encouragement were the wind beneath my wings.

I’d also be remiss not to express my sincere gratitude to the dedicated editors and reviewers who meticulously combed through this manuscript. Their insightful feedback, suggestions for improvement, and a keen eye for detail significantly enhanced the clarity and comprehensiveness of this book. Their expertise has undoubtedly made this a valuable resource for all aspiring 3D data scientists.

# Chapter 1\. Introduction to 3D Data Science

Imagine our world, like in the Matrix: a lot of numbers on what looks like a “moving spreadsheet” that is so rich it actually depicts the spatial tapestry. That’s the realm of 3D Data Science, our playground, if you will. Now, this field is rapidly transforming how we understand and interact with our complex, three-dimensional world.

It is like playing a detective game, but instead of solving mysteries, we want to unravel the secrets hidden within complex 3D data. From intricate protein structures to sprawling urban landscapes, 3D data science allows us to peer into a world invisible to the naked eye.

The best part? You do not need a PhD in rocket science to get started. A basic curiosity and a sprinkle of programming skills (think very basic Python) are all you need to dive into this exciting field with this book as your best friend.

Now, I can already share my favorite secret to successful 3D data science workflow. It unlocks a breed of Artificial Intelligence (AI) that can make sense of spatial information: Spatial AI. Spatial AI is a powerful “tool” that allows machines to perceive, reason about, and interact with the world in a way that mimics human spatial intelligence. It’s like giving computers a pair of eyes that can see beyond the flat screen, understanding the nuances of depth, distance, and orientation.

This powers autonomous vehicles navigating bustling cities or virtual reality experiences that transport us to fantastical realms. 3D Data Science enables Spatial AI to revolutionize industries across the board. But to truly grasp the power of this technology, we must first understand its foundational components:

Perception

How do machines “see” the world in 3D? We’ll explore the role of sensors like LiDAR, cameras, and depth sensors in capturing spatial information.

Reasoning

Once machines have perceived the world, how do they make sense of it? We’ll delve into the algorithms and techniques that enable spatial reasoning and decision-making.

Action

How can machines translate their understanding of the 3D world into meaningful actions?

By grasping these essential elements, we are putting our feet in the realm of 3D data science and spatial AI. Let us take some time to examine 3D Data Science through four sections, as shown in Figure 1-0.

![](assets/ch01_figure_1_1730138866281802.png)

###### Figure 1-1\. The Chapter’s Sections; 1: 3D Data Science and Spatial AI Concepts. 2: 3D Data Fundamental Building Blocks. 3: The Modular 3D Workflow. 4: 3D Data Science in the Industry.

First, let us investigate what exactly stands behind “3D Data Science” are. Then, we can focus on “3D Data”, and like LEGO bricks, check out its main building blocks. After that, we are ready to lay out the 3D Data Science Modular workflow. This will take us through the role of sensors like LiDAR, cameras, and depth sensors in capturing spatial information alongside the techniques that enable spatial reasoning and decision-making. Finally, we will quickly touch on an Industry View of 3D Data Science.

###### Note

This 3D Data Science book takes you on a Python journey that gives you ideas, tools, and techniques to develop new Spatial AI innovations. However, there is a lot to unpack, especially at a conceptual level. This is where this Chapter comes in: it lays the foundations to ensure you know how machinery works before making machines yourself. But be reassured that hands-on coding is coming right after.

It is time to wake up our neurons slowly. What exactly is behind “3D Data Science”?

# 3D Data Science in Brief

![](assets/ch01_figure_2_1730138866281836.png)

###### Figure 1-2\. [Figure caption to come]

Science is the process of asking questions about the world around us, gathering evidence to answer those questions, and using that evidence to develop explanations that can be tested and refined. It is based on observation, measurement, experimentation, and logical reasoning.

When it leverages 3D data, it forms an exploding field: 3D Data Science. It bridges the gap between our three-dimensional world and the science of extracting knowledge and insights from data. It encompasses a range of techniques, from processing complex 3D models to crafting stunning visualizations that reveal hidden patterns.

The good news is that no prior knowledge is needed! You just need a basic curiosity about how data science can be applied to the 3D world around us. But, of course, familiarity with concepts like statistics and programming (basic Python) is always helpful.

To get right onto the matter, I employed a specific word just before: dimension. To understand 3D data science, we first have to understand what a dimension is and what makes it 3D.

## “Dimensions” and 3D Data Science

What does the word “dimension” evoke in you? Is it something you tie to science fiction, like the Dark Dimension of some ethereal world? While not unrelated to fiction, in the context of science, specifically “3D Data Science,” the explored dimensions have a whole other meaning.

In essence, a dimension is a measurable aspect or characteristic of something. From a mathematical point of view, dimensions refer to the number of variables needed to describe a system or object. From a 3D Data Science perspective, dimensions often refer to spatial extent. Now, let me give you some examples.

A one-dimensional “object” can be described by a single variable, like the temperature of the water cooking or the number of pages you read with vigor. 2D data refers to information that is represented in two dimensions, typically with x and y coordinates. Digital images consist of pixels, each defined by particular x and y coordinates, analogous to geographical maps that depict places and features on a planar area utilizing latitude and longitude coordinates.

Extending, it is only logical to comprehend that the real world we inhabit is considered three-dimensional, with points in space defined by x, y, and z coordinates.

This is why when we relate dimensions to our visual perception system, we essentially refer to three-dimensional spaces that tie objects in a contextual surrounding. For instance, a chair is a 3D object because it has length, width, and height, allowing us to distinguish it from a picture of a chair, which is a 2D representation.

###### Note

We can push the dimension concept. An n-dimensional object or space can be described by n variables. While it’s difficult to visualize, mathematical concepts like higher-dimensional spaces are often explored in fields like physics and geometry. For instance, string theory postulates that the universe might exist in 10 or 11 dimensions (to this date). But of course, as we increase the number of dimensions, we add more complexity and possibilities to describe objects and systems.

Dimensions become the base that permits us to anchor the reality we experience. With 3D data science, we have a newfound way to try and mimic the analytical parts of what our brain does with this “3D data.”. So, suppose we can somehow get a hold of a virtual replica of observed three-dimensional shapes as some data groundwork on which we can do science. In that case, we digitally open the door to incredible brain-inspired possibilities. This chapter will unpack, step by step, how much potential 3D data science holds.

## Spatial AI: From Reality to Virtuality

3D Shapes dominate our physical world. If someone asks you to describe the room you’re in, you would likely describe your environment as an assembly of 3D shapes and geometries. As I write these lines, I identify my keyboard as the primary 3D subject and delineate each key, having a shape relating closely to deformed cubes. As I lift my head, my screen is standing still one meter in front of me in my current local spatial representation of my office.

When you break down this kind of positioning and observation behavior, it is amazing what our brain is capable of doing.

“When we open our eyes on a familiar scene, we form an immediate impression of recognizable objects, organized coherently in a spatial framework."1

A. M. Treisman explained in 1980 the complex mechanism of human visual perception in simple terms. For non-impaired human beings, it is often the primary source of information that our cognitive decision system can use to act on. Our brain extends itself and adapts quickly to new surroundings, retaining the most crucial information from our vision. If we take a deeper look, the brain receives just three “images” every second. These are then sorted and combined with the available prior knowledge to create the reality we experience.2

This mechanism is highly efficient, allowing us to brake at a red light or read and understand text. Our vision can also adapt to different attention modes, such as “orientation attention,” which conserves energy by not fully processing the surroundings, and “discover attention,” which functions in a “slow mode” while the brain collects data from our memory to gain a complete understanding of the scene.

With the help of advanced computational power and dematerialization, it is now possible to virtually replicate complex processes. Although replicating certain operations is complex, studying how humans interact with the environment can help us better understand the limits and mechanisms that can be used effectively. Let me share an example.

Figure 1-1 depicts such a process, with the relationship between the physical and digital worlds, specifically in the context of digital twins. The process begins in the real world, where sensors capture various physical objects or system aspects. These sensors can be anything from a camera capturing a building facade to a thermometer recording temperature. The captured data represents the as-is/as-built state of the physical world. This captured data is then processed and used to create what forms a digital replica of the physical object or system (E.g., a digital twin).

This digital twin resides in the virtual world. The fusion process permits the linking of the data from the sensors in the real world, which can be fed back into the digital twin. The simulations or models can be updated to reflect the changing conditions in the real world. This creates a feedback loop between the two worlds.

![](assets/ch01_figure_3_1730138866281869.png)

###### Figure 1-3\. The process of going from reality to virtuality in the context of Digital Twins. A sensor captures some aspects of our world, from which we want to get a replica to attach various processes.

Even at the molecular level, the constituting particles use specific geometries that give a functional meaning to what they describe. This fascinating trait can be primarily studied through 3D Data Science: the perfect combination of Mathematics, Computer Science, and 3D Data Expertise ([Figure 1-4](#ch01.xhtml_ch01_figure_4_1730138866281897)). Mixed, we obtain a mighty new branch that spreads wide applications and is intertwined within the most cutting-edge workflows.

![Une image contenant texte, cercle, conception Description générée automatiquement](assets/ch01_figure_4_1730138866281897.png)

###### Figure 1-4\. 3D Data Science is the intersection of Mathematics, Computer Science, and 3D Data Expertise. It capitalizes on this synergy and brings 3D Machine Learning, 3D Data Processing, and Geometry and Space Analysis to new frontiers.

It is a powerful area of study that is leading to spatial AI advances leveraging 3D machine learning, 3D data processing, geometry, and space.

###### Note

Chapter 2 reviews the principal concepts of Mathematics, Computer Science, and 3D Data expertise to help break down the main constituents. This ensures you are fully equipped with the knowledge and resources to fall back on if, along our journey, you feel like some concepts are evading your grasp (which is natural and happens more often than not).

Ho, but wait. Another term is coming in: spatial AI. This is a specialization of artificial intelligence that focuses on understanding and interacting with the world in 3D space. And this is precisely the outcome of the best 3D Data Science workflows: It involves the ability to perceive, reason about, and act upon spatial information. Let us take some time to infuse ourselves into the beautiful 3D Data Science journey and its impact.

## The Impact of 3D Data Science

Diving headfirst into 3D Data Science may not sound as exciting as diving with sharks. But, appropriately wielded, we can create an immersive experience to simulate a Megalodon Dive without the tiny risk of being eaten alive or missing air! If the 3D virus does not yet corrupt you and you are still figuring out how you can best get on board, let me first lay down some pragmatic motivation levers.

With rapid advances in Generative AI, the ability to generate original ideas and drive innovations is paramount. Finding a learning pathway that can offer such a degree of specialization has excellent potential. However, it is always tricky to balance over-specialization (if that even exists) with a more flexible generalist view that can be combined for advanced large-scale synergies. This may be the most significant advantage of 3D Data Science: the application reach is astounding. To break this down, let me give you a straightforward list that provides a clear view of what 3D Data Science can offer ([Figure 1-5](#ch01.xhtml_ch01_figure_5_1730138866281916)).

![Une image contenant texte, écriture manuscrite, dessin humoristique, Police Description générée automatiquement](assets/ch01_figure_5_1730138866281916.png)

###### Figure 1-5\. The 11 Reasons to Learn 3D Data Science

Let’s consider each of these elements:

1.  **Low-Entry Cost**: 3D data science is effortless to get started and can be pretty inexpensive. Minimally, you will need some terminal with internet access, and from there, you can create a world-changing product, a multi-million dollar valued company, or solve pragmatic problems. On top of this, most terminals, such as smartphones, hold a camera. This means that you can gather your 3D datasets using built-in sensors. Low-Entry Cost is a solid reason to get into 3D Data Science. It permits quickly building Proof of Concepts (POC) or Minimal Working Product (MVP) without significant investments, favoring technological velocity.

2.  **High Versatility**: 3D Data Science is one of the most application-oriented disciplines for developing solutions. I have seen the use of 3D Data Science in basically every existing industry described in the Global Industry Classification Standard (GICS). 3 This is relevant because development can be repurposed to solve a challenge in another domain, or you can aim at Cross-Domain markets.

3.  **Career Opportunities**: I take minimal risk in saying that the skills you learn here can drastically change your career. Whether you aim for higher earning potential, employment opportunities, finding new clients, or expanding your area of services, you will find 3D Data Science to be helpful. The demand for 3D Data Scientists is growing as more and more businesses and organizations realize this technology’s potential. It means that many job opportunities are available for those with the skills and knowledge to work in this field: these span data, coding, IT jobs, managerial, research, and law-making.

4.  **Cutting-Edge Technology**: Learning 3D Data Science can be challenging, but it is also a gratifying experience. By learning this field, you gain the skills to work on cutting-edge projects and impact the world. The field is heavily tied to the latest AI, Computer Vision, Computer Graphics, and Robotics research. These R&D outputs are then repurposed for innovative applications and future-oriented technology.

5.  **3D Data Abundancy**: As 3D scanning and imaging technologies become more affordable and accessible, the amount of 3D data generated is growing exponentially. Whether you choose a road where you create the data or curate existing 3D data repositories, the vast library of 3D assets describing real-world objects is an excellent lever for data-driven processes. On top of this, the ability to use 3D modeling techniques for creative purposes extends the available datasets. The 3D dataset can then be used to train machine learning models, create simulations, and visualize data innovatively.

6.  **Real-World Scenarios**: 3D Data Science permits addressing a wide variety of real-world scenarios, from improving product design to predicting the spread of diseases. For example, 3D Data Science is used to design safer cars, develop new drugs, and create more immersive virtual reality experiences. Its impact contributes to high-level autonomous AI, where we aim to design intelligent agents that can behave in a human-like manner. This research has led to advancements in autonomous cars, robotic arms, and 3D medical imaging diagnosis.

7.  **Societal/Environmental Impact**: At the time of writing this book, we are collectively aiming at better managing world resources and improving the design of our society to limit negative impacts on the well-being of our planet. 3D Data Science plays a crucial, pivotal role in these aspirations. Indeed, the ability to capture information, monitor progressions, plan new designs, and simulate scenarios over an accurate representation of the physical world opens astounding solutions.

8.  **Creative Tech Aspirations**: 3D Data Science naturally shows a tendency toward creative applications by combining perspectives from various research fields. Specifically, it unlocks the ability to model data, phenomena, and dynamic stories by anchoring creativity to 3D Representations. It is primarily seen in virtual experiences, video games, or other entertainment applications. It now spans new ways of digital marketing by leveraging creative processes using 3D, immersive technology, and animation. It is hard to find a clear glass ceiling to what can be done with 3D Data Science through leveraging creative processes.

9.  **Research, Development, Innovation**: While this reason overlaps cutting-edge technology, it is essential to state. 3D Data Science stems from the most cutting-edge R&D works but needs to be pushed further to create genuine innovations and transformation for the betterment of our society. It is one of the best ways to combine fundamental and applied research and transform this output into new products. As a result, 3D data science can sate any hunger for working in R&D, whether to generate new lines of knowledge or to develop a working solution for a specific industry.

10.  **Future-proofed**: As 3D technology develops, the demand for 3D Data Scientists is steadily growing. At the time of writing, there is a large shortage of skilled professionals in the space, and you can be confident that your skills will be in demand for many years. Once you understand the fundamentals of 3D data science, you can apply these skills in many different ways. Indeed, 3D Data Science is close enough to the conceptual layer but applied sufficiently to shift to new emerging technology and application needs quickly.

11.  **Global Demand**: 3D Data Scientists are in demand worldwide. This means you can find a career path in 3D Data Science wherever you are. As mentioned before, as long as internet access is available, you can create some magical 3D work. It is compatible with remote work and digital nomad adventures, depending on your preferred bracket (managerial vs. technical).

Aside from personal motivations and existing passions, these are my eleven most profound reasons for entering this space. You can adjust them to your situation, enhance their impact, or specialize and expand their outreach.

Let’s shift gears now and get into the specifics: Establishing the workflows for 3D Data Science.

# 3D Data: Fundamental Building Blocks

![](assets/ch01_figure_6_1730138866281931.png)

###### Figure 1-6\. [Figure caption to come.]

A.M. Treisman made the following observation: “When we open our eyes on a familiar scene, we form an immediate impression of recognizable objects, organized coherently in a spatial framework."1). This is a direct parallel to 3D data science, where the primary objective is to define the boundaries of a “digital environment”. In essence, we want to create a replica of the world we inhabit, which will serve as a robust foundation for our digital applications. This precise digital representation of the real world will then enable intelligent agents to perform tasks in a manner that resembles human behavior. Once these foundations are established, we can connect to decision-making elements that can be triggered through voice commands, manipulations, and other means.

The first step is to understand that we have a base, which is the real world. Then, we take this base and create what we call the low-level digital model ([Figure 1-7](#ch01.xhtml_ch01_figure_7_1730138866281948)). It’s essentially a geometric depiction of what we observe. Usually, most workflows stop here. But actually, to get to these so-called smart systems or digital environments on which you can act and make decisions, you need to go an extra step and create a high-level digital model. This is a model that can be used for reasoning services.

![Une image contenant bâtiment, église Description générée automatiquement](assets/ch01_figure_7_1730138866281948.png)

###### Figure 1-7\. From Real World to a High-Level Digital Model

What does this mean in practical terms? It means that we need to inject additional information on top of geometry, specifically semantics and topology. It could be knowing which portion of your model belongs to the pillars. Which portion belongs to the roofs? What is the statue used for? How do all these elements interact with each other? What are the relationships with one another? What would happen if this element had a fallback, or what physics is involved?

We aim to create a simple procedure that uses available data and information repositories to produce a semantic representation of a scene, which integrates concepts and their meanings.

How do we get there? In this scenario, a spatial sensor acts as our eyes to capture a digital spatial asset that is refined into a semantic representation using available knowledge, either directly or indirectly. Availability is often the first complication we encounter when it comes to developing online cognitive perception. Our memory-based structure is optimized to access required information quickly. However, replicating this process using a computer is incredibly complex, and creating a general solution that works for all situations is a significant challenge.

The second bottleneck when virtualizing a cognitive decision system is creating a semantic representation or figure. Gathering domain knowledge and attaching it to spatial data can lead to complex integration and mining challenges due to data types, sources, and representations.

So, basically, you want to model everything as it stands or extend from it to make some kind of simulation. This is what we are trying to encompass, and it’s the big scope of things regarding 3D Data Science. But let’s not build the system with the roof first. Let us lay the bricks, then move onto the mortar to hold them, and only after optimizing the tools to build faster will we achieve a more robust 3D Data Science workflow.

To start small, at a conceptual level, we need to combine the three main elements that result in accurate Semantic Representations: geometry, semantics, and topology.

## Geometry, Topology and Semantics

Understanding the interplay between geometry, topology, and semantics is crucial for extracting meaningful information from three-dimensional data. Each of these concepts provides distinct insights into the structure and meaning of spatial information.

### Geometry

Geometry encompasses the study of spatial properties, characterizing 3D shapes such as their size, position, orientation, scale, and distances between 3D shapes. Let us consider a house as an example of geometry ([Figure 1-8](#ch01.xhtml_ch01_figure_8_1730138866281968)). In this context, geometry defines the physical attributes of the house, including its dimensions, shape, and spatial arrangement.

![](assets/ch01_figure_8_1730138866281968.png)

###### Figure 1-8\. Geometric house example. Note the many different planes and surfaces that need to be represented in a model.

It involves quantifiable aspects such as the length and width of the walls, the height of the roof, and the angles at which different surfaces intersect. The geometry of the house can also be a description of the house with many discrete points sampled on the surface of the house’s structural elements. Or, the geometry can be an assembly of polygons defined by points, lines, and surfaces that describe the physical footprint ([Figure 1-9](#ch01.xhtml_ch01_figure_9_1730138866282003)).

![](assets/ch01_figure_9_1730138866282003.png)

###### Figure 1-9\. Points, lines, and polygons: three geometry “units” that are widely used as part of the various 3D data modalities in 3D data science workflows

Geometry is often the first step, and most workflows stop once it’s completed, failing to gather the profound insights needed for complex decision-making scenarios.

In a 3D data science workflow, once you acquire a sound geometry, you then need to define the topology.

### Topology

Topology focuses on the intrinsic properties of space that remain unchanged under continuous transformations, regardless of stretching, bending, or tearing. It deals with concepts like connectivity, adjacency, containment, and continuity. It may be harder to grasp; thus, let me try to clarify with, again, using the example of a house ([Figure 1-10](#ch01.xhtml_ch01_figure_10_1730138866282024)). Topology helps us understand the relationships between its constituent parts. For instance, it identifies that the walls are connected to form rooms, and doorways connect rooms. Topology allows us to analyze how different elements of the house are spatially related, providing insights into the layout and connectivity of the structure.

![](assets/ch01_figure_10_1730138866282024.png)

###### Figure 1-10\. Inside a house, several elements have topological relationships (for example, a bed is in a room, the sofas are next to each other, etc.)

It is a way to contextualize objects of interest within a 3D Geometrical Scene. This all sounds great in practice, but how do we bring meaning to the entities we are manipulating and defining topologically? Semantics.

### Semantics

Semantics refers to the meaning, interpretation, or significance associated with elements or structures in a dataset. It involves assigning labels, attributes, or classifications that provide context and understanding to the data. Again, in the context of a house, semantics enable us to describe and categorize its components ([Figure 1-11](#ch01.xhtml_ch01_figure_11_1730138866282041)).

![](assets/ch01_figure_11_1730138866282041.png)

###### Figure 1-11\. We identify doors and some furniture that can be described more deeply through semantics.

For example, semantics allows us to identify and label the kitchen, bedrooms, and living room. This additional layer of information goes beyond the geometric representation and provides a higher-level understanding of each part of the house’s purpose and function.

Naturally, each one of these pillars can be considered independently. However, to develop the most robust 3D Data Science Solutions, integrating geometry, topology, and semantics is a necessary component.

## Integrating Geometry, Topology, and Semantics

The synergy between geometry, topology, and semantics is crucial for comprehensive 3D data analysis. By combining these concepts, we gain a holistic understanding of spatial data. For example, in a 3D urban environment, geometry provides information about the physical structures, topology defines how these structures are connected, and semantics give meaning to various elements like buildings, roads, and parks. But we can even describe what we consider a base object, E.g., a chair. We can refine this object into its constituent parts and how each interacts with the others ([Figure 1-12](#ch01.xhtml_ch01_figure_12_1730138866282065))

![](assets/ch01_figure_12_1730138866282065.png)

###### Figure 1-12\. A Chair, described with its geometry, topology, and semantics: We have a chair composed of a backrest (patch 5), a seat (patch 6), and four legs (patches 1 to 4) that are located in a kitchen.

Now that we clearly understand what we are searching for and why, let me quickly illustrate a central data modality that is most often the base layer of R&D solutions: 3D Point Cloud Data.

## Introduction to Point Cloud Data

Entities and objects can be described at varying levels of detail. For instance, a point can represent a city, a person, or a country. However, in the field of 3D Data Science, data points are typically collected using a set of sensors. While single raster images or video streams can be useful in certain cases, they may only sometimes provide the necessary depth of information to emulate our 3D visual perception accurately. Therefore, a more comprehensive and diverse data foundation is often required.

Reality Capture devices allow for the capture of comprehensive 3D spatial information in the form of a point cloud, a spatial ensemble consisting of {X, Y, Z} coordinates, along with attributes that represent the recorded environment based on the strengths and limitations of the sensor.

The landscape of suitable hardware, software, and methodological choice has matured to the extent where it is possible to create digital replicas of the real world, ranging from Micro+ Level Scale to country-scale, as illustrated in [Figure 1-13](#ch01.xhtml_ch01_figure_13_1730138866282081).

![](assets/ch01_figure_13_1730138866282081.png)

###### Figure 1-13\. Multi-scale point cloud of different datasets at various scales.

Acquiring point clouds has become faster and more accessible with low-cost solutions. However, the software that supports these hardware advancements has not kept pace and is still facing challenges due to the 5 Vs of Big Data: volume, velocity, value, veracity, and variety, as illustrated in [Figure 1-14](#ch01.xhtml_ch01_figure_14_1730138866282098).

![](assets/ch01_figure_14_1730138866282098.png)

###### Figure 1-14\. The Five Vs of Big Data in the context of point clouds.

To explain this concept in simple terms, when we use different sensors and methods to collect data, we end up with diverse point cloud datasets that are large in size. This creates challenges in terms of processing speed and accuracy, as we need to ensure that the data is reliable and can be translated into useful information. Therefore, it is crucial to verify the truthfulness of the data and extract actionable insights from it in a timely and efficient manner.

It’s worth noting that the 3D Data Science workflow, which relies on point cloud datasets, is usually application-specific. The workflow follows a classic progression from gathering relevant data to creating deliverables. While the data acquisition step may be specific to the sensors and platforms available, point-cloud-as-a-deliverable is becoming more popular and is now the preferred choice for many industries. In this task-oriented scenario, point clouds serve as a spatial reference, which experts use to create other deliverables. As such, it is the project’s closest link to reality, providing accurate real-world information that can facilitate decision-making based on digital reality instead of outdated or interpreted information.

In many production operations, there is an expert who manually processes point cloud data to extract useful information. This specific process is time-consuming and is usually prone to human errors. The idea behind 3D Data Science is to integrate the expert’s knowledge into the data itself, giving spatial entities a semantic and topological meaning automatically. This will save time, reduce errors, and improve the overall efficiency of such operations.

Furthermore, transforming point clouds into application-specific deliverables can be quite time-consuming and require significant manual intervention. Because the volume and complexity of the information we have to process continue to grow, it is becoming increasingly challenging for human experts to manage it effectively, especially when dealing with conflicting data dispersed among various project stakeholders and platforms.

As a result, translating big point cloud data into more efficient processes is key for a sustainable system. This opens up a new generation of products and services that help decision-making and information extraction. In the next section, we’ll delve into efficient workflows to avoid task-specific and non-sustainable systems.

Before we move on, there is one important note to add. I purposefully illustrated with 3D point clouds to provide a visual representation of the challenges we face. But of course, as with any 3D Data Science workflow, viewing visuals independently from the 3D data modality doesn’t show the complete picture and suffers from hindrances. Therefore, in the pages that follow, let us find some initial workflow definitions to set up the most stable base for various applications.

# The 3D Data Science Modular Workflow

![](assets/ch01_figure_15_1730138866282111.png)

###### Figure 1-15\. [Figure caption to come.]

Have you ever wondered how Research and Development transitions into real-world applications? When building production-ready systems or tackling engineering challenges, understanding the significance of workflows in 3D data science is crucial. Indeed, having a system for managing repetitive processes and tasks in a particular order helps with understanding the whole picture while clearly delineating each step.

In 3D Data Science, workflows often share the same structure but provide different sequences or combinations based on the needs of an application. The word “application” is significant, as countless workflows can be used for data science applications. Depending on your specific goals, you may need to go in a particular direction. However, I propose taking a higher-level approach, identifying families of workflows that can be used more broadly and holistically. This way, you can select any of these workflows and tailor them to your needs. There are eight families of workflows defined that fall into this category ([Figure 1-16](#ch01.xhtml_ch01_figure_16_1730138866282127)).

![](assets/ch01_figure_16_1730138866282127.png)

###### Figure 1-16\. The 3D Data Science High-level workflow.

Let us explore the critical components of a 3D data science workflow and how they work together to create valuable solutions.

## 1\. Data Acquisition

The first step in getting this extra digital representation is to have a way to capture it. Sensors are used for this.

###### Note

We have other ways to capture data that do not stem from real-world scenarios but come from pure creativity, such as simulations and video games. In the next chapter, I will also include explicit ways to get these datasets or how to best source the information needed.

Capturing and analyzing data in three dimensions allows us to create precise representations of real-world objects and environments ([Figure 1-17](#ch01.xhtml_ch01_figure_17_1730138866282144)).

![Une image contenant funérailles, art Description générée automatiquement](assets/ch01_figure_17_1730138866282144.png)

###### Figure 1-17\. From real-world to 3D data representations with data capture vectors, methods, and processing pipelines

These representations are essential for urban planning, infrastructure management, and disaster response. The incorporation of 3D data improves our capacity to depend on accurate and trustworthy data representations for decision-making. Furthermore, integrating this data into digital twins can produce remarkably lifelike replicas of real-world assets and systems, thereby increasing the efficiency of simulation and analysis.

What does this look like in practice? Well, let us go through a six-step example as illustrated in [Figure 1-18](#ch01.xhtml_ch01_figure_18_1730138866282167).

![](assets/ch01_figure_18_1730138866282167.png)

###### Figure 1-18\. An example Data Acquisition workflow that doesn’t use on-site data acquisition techniques but leverages open data repositories

The first step is to identify an Open Data Portal. This example uses open data because, for these purposes, we do not want to go on-site to do a data acquisition, and this gives us a chance to assess what is openly available. Let’s start with an excellent resource for getting our hands on 3D point cloud datasets: [OpenTopography](https://opentopography.org/).

There, we can explore the Data Catalog (Step 2) and choose any from there that we would like to explore. For this example, let’s choose [Manawatu - Whanganui, New Zealand 2022-2023](https://doi.org/10.5069/G9SB43ZT). In Step 3, select a tiny region to access [point cloud data](https://portal.opentopography.org/lidarDataset?opentopoID=OTLAS.112023.2193.3). Next, select the option to generate a 3D point cloud web browser and remove the generation of TIN. Finally, check the use license (CC BY 4.0) and the data citation (Horizons Regional Council, Toitū Te Whenua Land Information New Zealand (LINZ) (2023). Manawatu - Whanganui, New Zealand 2022-2023\. Collected by Landpro, distributed by OpenTopography and LINZ. https://doi.org/10.5069/G9SB43ZT. Accessed: 2023-11-14), to submit our job and obtain our 3D results. If satisfied, we can download our dataset and the license for clarity.

Now that we have our 3D dataset available, let’s consider the next step in the overall pipeline.

###### Tip

You will find methodologies and tools for 3D Data Acquisition in Chapter 2 (software), Chapter 3 (methods and tools) and Chapter 17 (Spatial AI ideas).

## 2\. Pre-Processing

In a 3D Data Science Workflow, it’s essential to go through a data pre-processing step. Clean, noise-free, and manageable datasets are needed to form the base for extracting significant features for further processing, such as registration, segmentation, and classification. This process is divided into six main categories ([Figure 1-19](#ch01.xhtml_ch01_figure_19_1730138866282185)): data profiling, data cleaning, data reduction, data transformation, and data enrichment and data validation. Almost systematically, pre-processing pipelines have a significant focus on addressing noise reduction and missing data issues.

![](assets/ch01_figure_19_1730138866282185.png)

###### Figure 1-19\. A high-level view of the six main components of data pre-processing workflows

We’ll review each step in greater detail, but first, let me synthesize each of these steps very simply. Data Profiling is straightforward: it involves getting a good understanding of the data at hand. Data Cleaning then focuses on dealing with noise and missing data, particularly in scenarios like collecting data in adverse weather conditions. Data Reduction involves sampling strategies and dimensionality reduction techniques, while Data transformation includes normalizing, scaling, and selecting features.

Let’s execute some code to demystify data pre-processing. To do that hands-on without setting up a local environment, we can use a Cloud Solution, Such as Google Colab.

For this, you can open and Execute the Python Script online: [First 3D Steps](https://colab.research.google.com/drive/1huO02sMchFeGO8z9NRTqVnMQyNhd81Hq?usp=sharing), or use the following code if you are already well-versed in Python:

```
#Import the first library
import numpy as np

#Import the second library
import matplotlib.pyplot as plt

# Define the coordinates of the cube vertices
vertices = np.array([
 [-1, -1, -1], [1, -1, -1], [1, 1, -1], [-1, 1, -1], [-1, -1, 1], [1, -1, 1], [1, 1, 1], [-1, 1, 1]
])

# Define the edges of the cube
edges = np.array([
 [0, 1], [1, 2], [2, 3], [3, 0], [4, 5], [5, 6], [6, 7], [7, 4], [0, 4], [1, 5], [2, 6], [3, 7]
])

# Create a figure and axes object
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')

# Plot the cube vertices
ax.scatter(vertices[:, 0], vertices[:, 1], vertices[:, 2])

# Plot the cube edges
for edge in edges:
 ax.plot(vertices[edge, 0], vertices[edge, 1], vertices[edge, 2], color='black')

# Set the axis labels
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')

# Show the plot
plt.show()
```

Here, we simply create a 3D Cube composed of vertices (points) and edges (lines between points) and then draw it in Euclidean Space.

After this, we could Transform the dataset, the cube, by, for example, translating or scaling it:

```
# Translate the cube by (1, 1, 1)
vertices_translated = vertices + np.array([1, 1, 1])

# Scale the cube by a factor of 2
vertices_scaled = vertices * 2

# Create a figure and axes object
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')

# Plot the original cube vertices
ax.scatter(vertices[:, 0], vertices[:, 1], vertices[:, 2], label='Original Cube')

# Plot the translated cube vertices
ax.scatter(vertices_translated[:, 0], vertices_translated[:, 1], vertices_translated[:, 2], label='Translated Cube')

# Plot the scaled cube vertices
ax.scatter(vertices_scaled[:, 0], vertices_scaled[:, 1], vertices_scaled[:, 2], label='Scaled Cube')

# Set the axis labels
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')

# Add a legend
ax.legend()

# Show the plot
plt.show()
```

###### Note

The corners of the original cube are blue, the scaled cube is green, and the translated cube is orange.

Transformations extend the case of translation and scaling, and we are going to dive deep into this aspect in the following chapters. Once this is well-constrained, we usually move on to the data enrichment phase. It is linked to what is called feature extraction. We aim to derive values from the data that enrich the overall understanding. These values are features, and they need to address three properties:

*   They need to be informative. There is no use in deriving things that do not give us more information than we have.

*   They need not be redundant. If we can, we have to limit them to things that provide substantial information, not very, very limited information.

*   Finally, they need to play the role of facilitator in downward processes.

###### Note

Let me illustrate a classic 3D object classification task: You want to know if a 3D object is a chair or a table. You need to extract some information as features from the data so that it can be helpful for your model (e.g., size, point distribution along the Z-axis, height). Various approaches exist, whether part of feature engineering phases or included within major deep learning architectures.

At this stage, we can already note the influence and importance of understanding the larger goal of the targeted application. Different applications, such as structural deviation analysis, semantic segmentation, classification, and 3D modeling, require varying pre-processing and feature computation levels. Finally, we go through the data validation phase to ensure we answer the specific criteria we established.

###### Warning

Additional steps are often needed when processing data. These may include preparing a zone of interest that provides greater detail, creating acceleration structure data, computing pre-features, and transforming the 3D dataset into a helpful format for our objective(s). Therefore, it is important to remember that the serialization of the workflow modules may vary in practice.

Once we have achieved our goal of transforming the initial messy data into a refined and valuable dataset, we are ready for registration challenges between datasets.

###### Tip

3D Data Pre-processing is extensively used in every chapter, with various depth depending on the end goal.

## 3\. Registration

When dealing with multiple datasets from various perspectives, aligning them into a unified frame of reference becomes crucial. Whether bringing together scans of the same object or photographs taken from different angles, registration workflows enable holistic analysis and understanding. Additionally, data registration deals with scenarios where you have incomplete data and need to be able to translate, rotate, and scale components that are inside. A typical scenario is if you have two “scans” from two different perspectives and you want to bring them both into one perspective (E.g., [Figure 1-20](#ch01.xhtml_ch01_figure_20_1730138866282211)).

![](assets/ch01_figure_20_1730138866282211.png)

###### Figure 1-20\. Data Registration. In this case, we have two scans from photogrammetry assets that we want to merge. We first extract some features of interest and then apply a registration technique that leverages these features to align the two datasets in one common frame of reference.

We refer to this task as data registration, where the goal is to go from two local coordinate systems to one common frame of reference, where the datasets are coherently aligned. This also refers to inter-platform registration, where you have different perspectives, different scales of acquisition, and different data typologies down the line. However, the process is a bit more complex and can involve data calibration or data fusion subtasks, which extends the scope of the book. Now, let us move on to the most predominant module in 3D Data Science Workflows: Semantization.

###### Tip

You will find global and local registration Python solutions in Chapter 6.

## 4\. 3D Data Classification (Semantic Injection)

What we classically cover in the 3D Scene Understanding framework is the task of Semantization, which we will refer to as Classification. The main goal of this step is to understand the input data and to interpret the different parts of the sensor data. For example, we have a point cloud of an outdoor scene, such as a highway, collected by an autonomous robot or a car. The goal of classification is to figure out the main constituting parts of the scene, so knowing which parts of this point cloud are roads, which parts are buildings, or where the humans are. It is, in this sense, an overall category that aims at extracting specific semantic meaning from our sensor data. And from there, we want to add the semantics at different granularities.

Let me describe each of these techniques represented in [Figure 1-21](#ch01.xhtml_ch01_figure_21_1730138866282230) with a bit more texture.

![Une image contenant texte, capture d’écran, bougie Description générée automatiquement](assets/ch01_figure_21_1730138866282230.png)

###### Figure 1-21\. The three main semantization techniques/ 3D Bo Object Detection (Bounding Box Detection), 3D Semantic Segmentation, and 3D Instance Segmentation.

3D Object Detection

3D object detection techniques, or bounding box detection techniques, enclose the object. It is a vital component for a lot of applications. Basically, it enables the system to capture objects’ sizes, orientations, and positions in the world. As a result, we can use these 3D detections in real-world scenarios such as Augmented Reality Applications, Self-driving cars, or robots that perceive the world through limited spatial/visual cues. Nice, 3D cubes that contain different objects. But what if we want to fine-tune the contours of objects?

3D Semantic Segmentation

With Semantic Segmentation techniques, we are able to attack one of the most challenging tasks: assigning semantic labels to every base unit (i.e., every point in a point cloud) that belongs to the objects of interest. Essentially, 3D semantic segmentation aims at better delineation of objects present in a scene. A 3D Bounding Box Detection on steroids, if you will. This method provides semantic information per point, allowing us to go deep in our analysis. However, a limitation still remains: we cannot directly handle different objects per category (class) we attack. Do we have techniques for this as well?

3D Instance Segmentation

Yes! And it is called 3D instance segmentation. It has even broader applications, from 3D perception in autonomous systems to 3D reconstruction in mapping and digital twinning. For example, we could imagine an inventory robot that identifies chairs, is able to count how many there are, and then moves them by grasping them by the fourth leg. Achieving this goal requires distinguishing different semantic labels as well as different instances with the same semantic label. I would think about instance segmentation as a Semantic Segmentation step on Mega-Steroi ds.

###### Note

The semantization module is heavily targeted by new Artificial Intelligence approaches and sees the interplay of 3D Machine Learning and 3D Deep Learning methodologies. We will spend a large chunk of the book on these topics to ensure you have the most cutting-edge understanding and methods to deal with these complex tasks.

At this stage, 3D geometries and semantics are extracted and attached to the entities. Let’s consider the structuration and modeling module.

###### Tip

You will find methodologies and Python solutions leveraging principles, algorithms and AI approaches in Chapter 9 (3D Shape Recognition), Chapter 12 (3D Segmentation and Clustering), Chapter 13 (Unsupervised Segmentation), and Chapters 14 to 17 (From 3D Machine Learning, to 3D Deep Learning and Spatial AI)

## 5\. Structuration / Modelling

Structuring 3D datasets is often overlooked but crucial. This step ensures that the data is organized in a way that allows for easy manipulation and understanding. It also ensures that you can create coherent models that perfectly suit simulations or the underlying phenomenon that the data is trying to capture. We can leverage structuration techniques like constructing hierarchical trees to contribute to faster processing and analysis ([Figure 1-22](#ch01.xhtml_ch01_figure_22_1730138866282267)).

![](assets/ch01_figure_22_1730138866282267.png)

###### Figure 1-22\. Example of an Octree Construction on top of a 3D Point Cloud and its associated out-of-core storage file system

Indeed, we often need to switch between the data structure that we deliver and what is directly underlying it. When we deal with 3D Data, we have an ensemble of geometries that we need to connect through a topological data structure and semantic pointers extracted. We need to overcome this obstacle, and we usually achieve having a data structure that coherently organizes our three pillars for the application or many applications.

###### Tip

When dealing with 3D Geometry, we often resort to acceleration structures, such as kd-trees, binary trees, and octrees, to speed up processes. But more on that will be discussed in later chapters.

At this stage, if we keep the linear progression of modules, we have a dataset with 3D sound geometry, semantics, and topology. As a result, we have all of the elements needed to proceed to the analytical step.

###### Tip

Chapter 4 is your Python and methodological guide to best structure your 3D Datasets. Chapter 10 complements Chapter 4 by giving you advanced modelling techiques.

## 6\. 3D Data Analysis

Once the structure is clear, analytical workflows come into play. Here, the goal is to describe the data accurately, understand trends, and make inferences. This phase forms a significant part of the overall workflow, as it uncovers insights hidden within vast amounts of data ([Figure 1-23](#ch01.xhtml_ch01_figure_23_1730138866282287)).

![](assets/ch01_figure_23_1730138866282287.png)

###### Figure 1-23\. Example of a decomposition of a 3D point cloud dataset of a library into its main segment constituent. Are they pertinent?

For example, we can extract valuable insights to gain a better understanding of the underlying 3D data by analyzing the spatial relationships between objects, their geometries, and their semantic meaning. These analytical tasks enable us to identify patterns, detect anomalies, and predict future trends, which can be incredibly useful in various fields. Moreover, by leveraging 3D geometries and topology, we can perform complex analyses that would not be feasible using traditional non-3D data science methods. Ultimately, the ability to extract useful information from 3D data opens up new possibilities for innovation and problem-solving, making analytical tasks a critical component of the 3D data science workflow.

###### Note

Analytical tasks are intertwined with the application at the end. However, we often rely on standard sub-workflow that leverages models to make inferences and predictions. As this is a large part of the challenges we encounter with 3D modeling, I will cover this stage in depth in Chapter 8.

## 7\. 3D Data Visualization

Building visualization and rendering pipelines adds more understanding to the data. Visualization workflows make it easier for people to grasp complex information by enhancing the capacity to present the data effectively. It’s a vital component that ties together the other workflow modules. When you think about something, do you feel that you create some kind of visual representation? If we were to talk about rare species, like the Narwhal (Monodon monoceros), if you already have some “data/knowledge points” on it, you would immediately picture these “unicorns of the sea,” known for their long spiral tusks.

###### Note

I got a bit into Narwhal recently. I have never seen any of them, but now, I know that I need to go to the Arctic waters near Canada and Greenland to get a chance to spot some of these beautiful creatures. I learned they are social creatures, often found in “pods” and with impressive diving abilities. I mean, I am happy if I can hold 1.5 minutes underwater; Narwhals can dive to depths of up to 1,500 meters (4,921 feet) and remain submerged for extended periods, often over 25 minutes. What a marvelous power!

And this shows how instinctive “data visualization” is for us. We have tremendous capabilities to make robust sense and synthesize or represent various topics with visual support. In the case of analytical work, we could specify these “support” with regard to their scope, as shown in [Figure 1-24](#ch01.xhtml_ch01_figure_24_1730138866282304).

![](assets/ch01_figure_24_1730138866282304.png)

###### Figure 1-24\. Data Visualization for Analytics, and the main points

But even more powerful is the ability to handle 3D geometries and attributes that represent real objects with our modern computing systems. Indeed, this lays an essential tools for us to create better visuals that can serve any goal we set ourselves to with more precision.

And speaking about pertinency, have you heard about Jacques? Not the Belgian singer Jacques Brel, not the French ex-president Jacques Chirac, not the Naval Officer Jacques Cousteau, but [Jacques Bertin (1918–2010)](https://fr.wikipedia.org/wiki/Jacques_Bertin_%28cartographe%29)?

It is hard to speak about Data Visualization without mentioning Bertin’s visual variables. They were introduced by French cartographer Jacques Bertin and are fundamental attributes that can be used to represent data graphically. They provide a way to encode information visually, clearly, and effectively. Figure 1-21 illustrates these variables, which include orientation, size, shape, color, texture, value, and position.

![](assets/ch01_figure_25_1730138866282318.png)

###### Figure 1-25\. Bertin’s variables

By strategically selecting and combining visual variables, we can create effective visualizations that simplify complex information for viewers to interpret. And now, it is time to tie these modules to the application layer.

###### Tip

You will find some inspiration for your 3D Visualization goals in Chapter 5 and Chapter 7.

## 8\. Application (Software) Development (Optional)

The focus here is on the meticulous development and deployment of our developed models and algorithms. While this book does not intend to give you a complete solution to application development, let me share a simple view of the critical phase as shown in ([Figure 1-26](#ch01.xhtml_ch01_figure_26_1730138866282336)).

![](assets/ch01_figure_26_1730138866282336.png)

###### Figure 1-26\. The main bricks of the application module that aim at delivering production-ready solutions

As you may notice, by that point, you should already have stage 1, environment setup, and stage 2, model/algorithm stack, done. This is through the previous steps. However, during this production cycle, we usually refactor the code and make sure it is optimized to run as smoothly as possible. Also, compatibility checks follow, providing seamless integration with the target deployment environment, be it a cloud-based infrastructure, edge computing devices, or an existing system. This means that, especially for the models, we have to consider dependencies and craft a data processing pipeline that seamlessly processes 3D datasets. The focus here is on optimization—ensuring efficiency and processing capabilities.

###### Note

Imagine you are developing a 3D computer-aided design (CAD) application for architectural design. The environment setup involves installing and configuring software libraries such as OpenCASCADE for geometric modeling and PyTorch for deep learning integration and ensuring compatibility with the target operating systems used by architects and designers.

This is where we usually decide on a deployment strategy that aligns with real-world deployment scenarios. The idea is to define the approach taken to deploy software changes from development environments to production environments. This is part of your software architecture definition. I encourage you to read the following book if you intend to make your 3D Data Science Journey a real product: [Fundamentals of Software Architecture (O’Reilly, M. Richard, N. Ford)](https://learning.oreilly.com/library/view/fundamentals-of-software/9781098175504/).

###### Note

To extend the paragraph above, if you intend to transform your computer code solution into a tangible, marketable product, then you have the choice among several productization methods. You could create a standalone application (), a Software-as-a-Service (SaaS), an Embedded Software, a Software Component, or even offer a professional service. Creativity does not stop at the science behind the data only. But the choice of offering naturally impact the architecture of your software.

Nowadays, you can benefit from cloud deployment, which provides scalability and accessibility and may help you minimize downtime, reduce risks, and ensure successful and efficient implementations.

###### Note

I have another example. In the domain of geospatial analysis, utilizing cloud services like Amazon AWS or Google Cloud Platform ensures the scalability and accessibility of users globally’ analysis and visualization of large-scale 3D spatial datasets.

Now, once your solution is live, there is still some important stages: rigorous Production Testing is essential to validate the robustness and scalability of your deployed 3D data science application. This entails performance testing to evaluate response times and resource utilization, stress testing to assess peak load handling, and security testing to fortify against vulnerabilities. This is Phase 1, which mostly involves internal testing.

Imagine deploying a 3D medical imaging application for tumor detection. In the production testing phase, performance testing assesses the application’s ability to process high-resolution 3D medical images efficiently. Stress testing evaluates how the system handles simultaneous requests from multiple medical professionals, while security testing ensures patient data confidentiality. But there is still a major component missing, which is taken care of by what I call Production Test Phase 2\. It usually involves a pilot phase that initiates the rollout to a limited user base and collects initial feedback and insights. Staged deployment follows, with a gradual expansion to larger user groups.

This specific process is a “world in its own.” It largely extends the scope of this book but is also super interesting whenever you are ready to turn your ideas into products. Therefore, I can recommend a series of 7 books that will guide you step-by-step through the process of realizing a great Software product:

*   [The Pragmatic Programmer](https://www.amazon.com/Pragmatic-Programmer-Journeyman-Master/dp/020161622X) by David Thomas and Andrew Hunt.

*   [Modern Software Engineering](https://www.amazon.com/Modern-Software-Engineering-Discipline-Development/dp/0137314914) by David Farley

*   [Code Complete: A Practical Handbook of Software Construction](https://www.amazon.com/Code-Complete-Practical-Handbook-Construction/dp/0735619670) by Steve McConnell

*   [Software Engineering at Google](https://www.oreilly.com/library/view/software-engineering-at/9781492082781/) — by Titus Winters, Tom Manshreck, and Hyrum Wright

*   [Fundamentals Of Software Architecture](https://www.oreilly.com/library/view/fundamentals-of-software/9781492043447/) by Mark Richards and Neil Ford.

*   [Software Architecture The Hard Parts](https://www.oreilly.com/library/view/software-architecture-the/9781492086888/) by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani.

*   [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) by Chip Huyen

At this stage, you should have a clearer idea of what lies behind the 3D Data Science Workflow. Understanding these processes paves the way for groundbreaking advancements, whether it’s capturing data, pre-processing, registering, extracting semantics, optimizing datasets, analyzing, visualizing, or tailoring to specific applications. But in the world of 3D data science, automation is key. While automating these workflows is no easy feat, achieving a certain level of automation brings immense benefits. Let’s explore this next.

## The Case of Automation

In production, streamlining our team’s tasks and workflows can greatly improve project execution. Indeed, effective workflow management allows us to build, automate, and manage workflows, gaining a clear understanding of the entire process. It helps eliminate confusion and chaos and simplifies processes. One aspect is specifically central: automation. Automating tasks provides benefits, as illustrated in Figure 1-23.

![](assets/ch01_figure_27_1730138866282351.png)

###### Figure 1-27\. The gains of automation in 3D Data Science

Related to 3D Data Science, we can extend the thought from a human-centered process to an autonomous workflow. This orients our goal to develop automation and Spatial AI to speed up inference processes. It is crucial when developing workflows that encompass semantization tasks, such as where objects must be identified.

When we look at the industry’s perspective, we see that Robotics research has made significant progress in providing autonomous 3D recording systems. These systems can capture a 3D point cloud of environments without any human intervention. However, just collecting datasets without context is not enough to make a valid decision. We need the knowledge of experts to extract the necessary information and create viable data support for decision-making.

Automating the process of fully autonomous cognitive decision systems is an attractive prospect. However, it poses significant challenges, primarily related to knowledge extraction, integration, and representation of 3D data. Therefore, the structuring of 3D datasets must be designed in a way that allows computers to use them as a basis for information extraction through reasoning and agent-based systems. This paves the way for understanding how 3D data science relies on 3D data expertise, which requires proficient knowledge management. Achieving this is the ultimate stage of automated workflows ([Figure 1-28](#ch01.xhtml_ch01_figure_28_1730138866282369)).

![Une image contenant texte, cercle, conception Description générée automatiquement](assets/ch01_figure_28_1730138866282369.png)

###### Figure 1-28\. The Organization of knowledge for reaching 100% automation and reasoning with 3D Data Science

That is why it is key to approach the first subproblem by considering the data acquisition process and the different factors influencing it. Imagine if we attempt to understand the origin of data characteristics by understanding the influences of the characteristics of the acquisition process and the different factors influencing it. Such an understanding allows for the anticipation of data characteristics. This understanding requires explicit knowledge of the domains of data, scene, and data processing and the influence between these domains. Therefore, we identify three main areas:

Data Knowledge

The data domain is composed of knowledge about the data’s characteristics and knowledge about the acquisition process (e.g., acquisition methodology, acquisition technology, acquisition instrument).

Domain Knowledge

The domain of the digitalized scene is composed of knowledge about objects, their distribution in the scene, the scene context, and external factors.

Analytical Knowledge

Finally, we need knowledge of algorithms (e.g., conditions of use, purpose of the algorithm, configuration, preferred usage conditions) to be used in our workflows.

If we can design our systems with these in mind, we can be sure that moving to full automation will not lead to devilish retro-engineering of our modules.

Now that we have lined up the various workflow modules and the case of automation, are we on a straightforward path? Well, there are a fair number of challenges that you should be aware of to better grasp the path that lies ahead.

## Workflow Challenges in 3D Data Science

We are interested in real-world applications, so it’s very important to understand the challenges that we’re going to face. What should we be careful about? What are the limitations of 3D Data Science? Let’s explore in a synthetic way what I compiled for you here. Basically, whenever we have a real-world data science workflow, we’ll always have three main phases: data preparation, model(s) building to answer a specific task, and inference and analysis. With these steps in mind, I compiled eight main challenges that we are going to face ([Figure 1-29](#ch01.xhtml_ch01_figure_29_1730138866282384)).

![](assets/ch01_figure_29_1730138866282384.png)

###### Figure 1-29\. The Main Workflow Challenges in 3D Data Science

These challenges do not have a specific order, but I linked them in a logical way inspired by the main workflow presented in [Figure 1-29](#ch01.xhtml_ch01_figure_29_1730138866282384).

### 3D data acquisition challenges

It’s very important to understand where the data comes from, especially when you try building the architecture so that you are sure that it will be tuned to your application. Remember, here we will be in a narrow application of data science, being very specialized and high-performing on specific real-world applications. In this case, you have different sensors. For example, LiDAR sensors, active sensors, and passive sensors. You have different platforms, which could be mobile or static. You also have other methods of acquisition, which makes the process of gathering data less straightforward, and it’s good to frame how the data was collected before using it.

### 3D data pre-processing

Before pushing a data set into an architecture, there is almost always a need to pre-process the data to make sure that it will work, as seen before. It can be as simple as just translating, rotating the data, normalizing to a specific range, or tiling and sampling to be sure that you always have the same amount of points that will pass through the network. Those are examples of pre-processing 3D data in general for 3D deep learning applications. This stage poses some challenges about which pre-processing we should do and how we should do it.

### 3D data augmentation

Usually, we will not have a sufficient number of annotated data sets, which means that to ensure that we encompass the full range of variation within an application, we need to do some augmentation. This could be noise injection, data synthetics, or stuff that will make rotations on your data, translation, or scaling, all to extend the possible configuration of your data sets, for example.

### Lack of annotated dataset

One of the biggest challenges in 3D Data Science is the need for annotated data sets. Indeed, we often rely on models that learn from annotated data. To train such a model in a supervised manner, you need data that is labeled. This specific point is steep when dealing with 3D data. There are very few annotated 3D scenes with both data and semantics (labels) available, and it is even harder to find them for specific applications. This makes it challenging to train models accurately using supervised learning techniques.

Let us consider an example that speaks for itself. I used to work for Cultural Heritage Projects. In this line of work, having a dataset that you gather on-site will mean that you will usually not find another specimen of this specific object. You need to give another layer of abstraction about an encompassing class that you want to classify your data onto. This is extended to all applications finding enough objects per class for annotating the scope of having a semantic segmentation or, in saying, segmentation workflow. It’s usually bogged down to having a lot of data, which is not really possible. That is a big problem. This complexity extends even more when trying to have multimodal data sets which are nicely annotated. There is a big saying: garbage in, garbage out. You always need to make sure that when you want to push something in a production-ready environment, you need to make sure what you train on is super top-notch label data. Usually, that means a lot of human supervision and a limited amount of unsupervised mechanisms to try and facilitate the labeling process because it can be quite time-consuming. This is a big challenge.

### Computational resources

This is a massive challenge as well. We are playing with huge data sets with deep learning, and that’s what will trigger our need to go into deep learning rather than classical machine learning. We will need massive datasets. However, if you have a very small data set, machine learning usually performs better if you are not getting the intersection of a union and just the top one. This is the first challenge. Then, there is another one, which is computational resources at your disposal.

We deal with extremely complex tasks. We need to do a lot of successive operations in the most efficient manner. Usually, training deep learning models on the CPU only is not recommended for production-ready applications. However, inference on CPU is another matter. But for training, we will need to be careful to make sure that our computation executes on the GPU, which is much more performance-oriented, or a tensor processing unit, GPU for the graphical processing unit. All right. Two other things mean that we need to move to cloud computing or parallel computing. And if you’re on the GPU with Cuda, we will deal with that a bit later on. But that means usually you have all your parallel computing handled for you. That’s why it’s much more efficient to use all the Cuda cores at your disposal.

### Model building

Model building is a significant challenge because first, we will need to define which paradigm we will choose and which mechanism to use. Then, we have to select a specific task, and then, after, we will have to choose a specific method to achieve the functions that we want. Then, we need to make sure that we define the training, the inference, and how we generalize it with the right proportions to be able to perform. That means also monitoring the performance and making sure that we get the highest performance possible. This is the biggest challenge.

### Explainability

What do interpretability and explainability mean? Here, there are several layers, and the model will make a lot of complex computations to find then the optimal parameters for performing a specific task, which means that it’s usually, with these models, pretty hard to understand exactly the rules or the logic behind how the models work. This is something that you will find a lot whenever you deal with an artificial neural network. Some work is being done in deep learning, explainability, and explainability AI, which is very interesting and will be covered in the later chapters (Chapter 8 and Chapter 10).

### Performances and stability

The final challenge is performance and stability. You want to have the best performance for your model on a specific task or multiple tasks, and you also want stability, which means that either during your training or inference or both, you want your model to perform smartly and robustly. For the training, it means that you wish to have a manageable number of variations per epoch. This is the extreme case, but that happens. In the case of inference, what you aim at having is really something that can generalize well. Make sure that you prepare your data in a way that really represents what you will want to have as a real-world application.

Remember, we are not looking at something from an academic perspective or research perspective, where it’s fine to build a theory with no direct application. We want to solve real-world pragmatic problems. That’s why we need to make sure that all of these challenges are addressed whenever we solve the issue at hand. It’s very good to have these eight points in mind as you think about 3D data science. It will guide you through the full course of the book and beyond to ensure that whenever you build something, it rightly addresses all of these challenges.

# 3D Data Science in the Industry

![](assets/ch01_figure_30_1730138866282398.png)

###### Figure 1-30\. [Figure caption to come.]

Before wrapping up this chapter, I would like to offer you an optional view of how 3D data science is used in practice. You will find the extended view on the website learngeodata.eu [article to come], which delineates the major fields that likely encompass most of the applications you will encounter when dealing with 3D data science.

There are many tasks in each field, supported by roles in 3D engineering, 3D analysis, 3D reconstruction, or 3D visualization. Then, for each of these tasks and roles, you can define a workflow around various knowledge pillars. Framed this way, a clear and easy path emerges, enabling us to navigate how we go into these different categories ([Figure 1-31](#ch01.xhtml_ch01_figure_31_1730138866282425)).

![](assets/ch01_figure_31_1730138866282425.png)

###### Figure 1-31\. 3D Data Science in the Industry

Identifying fields, applications, and roles can give you an idea about the process and targeting needed before moving on to the definition of a workflow. Such a workflow can be derived from careful observation and research curation of current industry players.

# Summary

You have taken your first steps into the real world of 3D data science. We studied the significant role of dimensions in science and how Spatial AI uses geometries as a base to mimic the analytical parts of what our brain does with “3D Data”. It is a good practice to quickly review the learning points before proceeding to the next stage.

For this first chapter, you want to make sure these 9 key learning points make sense:

*   3D data science analyzes three-dimensional data to extract knowledge and insights. It bridges the gap between our three-dimensional world and the science of data.

*   Spatial AI is a specialization of artificial intelligence that focuses on understanding and interacting with the world in 3D space. It is the outcome of the best 3D data science workflows.

*   A dimension is a measurable aspect or characteristic of something. In 3D data science, dimensions often refer to spatial extent.

*   3D data science offers a lot of opportunities, such as low entry cost, high versatility, and a future-proofed career path.

*   Geometry, topology, and semantics are crucial for extracting meaningful information from three-dimensional data. Geometry encompasses the study of spatial properties. Topology focuses on the intrinsic properties of space. Semantics refers to the meaning, interpretation, or significance associated with elements or structures.

*   Point cloud data is a central data modality in 3D data science. Point clouds are spatial ensembles consisting of {X, Y, Z} coordinates, along with attributes that represent the recorded environment.

*   The 3D Data Science Modular Workflow includes data acquisition, pre-processing, registration, 3D data classification, structuration/modeling, 3D data analysis, 3D data visualization, and application development.

*   Automating 3D data science workflows is crucial for efficiency and scalability.

*   Workflow challenges in 3D data science include 3D data acquisition, 3D data pre-processing, 3D data augmentation, lack of annotated datasets, computational resources, model building, explainability, performance, and stability.

Feel free to refer back to our established workflow definition that will constitute the basis of our endeavors in this book. Now, it is time to explore the essential resources and tools to help you set up your 3D Data Science Journey.

###### Tip

As you progress through this book, you will find that each chapter holds an “exercise” proposal that you can do to self-assess your capacity to apply what you have learned through a small hands-on project. For this chapter, I propose to familiarize yourself with point cloud data, a core component of 3D data science. For this, you can move in 5 steps:

1.  As discussed in the sources, OpenTopography provides a variety of 3D point cloud datasets. Visit the website and select a dataset that interests you. Consider factors like location, size, and point density.

    1.  Download a small portion of the chosen dataset.

        1.  Visualize the point cloud: Numerous tools are available for point cloud visualization, which we will cover in the next Chapter. As a first layer, feel free to explore your point cloud with the generated viewer from OpenTopography to avoid installing software at this stage.

        2.  Observe the point cloud and try to identify distinct features or objects. What shapes or patterns can you discern? Can you make any inferences about the environment or objects captured in the point cloud?

    2.  While you’re working with a small point cloud subset, reflect on how the 5 V’s factors (volume, velocity, value, veracity, and variety) might pose challenges when dealing with large-scale point cloud data.

2.  Consider the pre-processing steps that might be necessary to clean and prepare this point cloud data for further analysis or model training.

This exercise focuses on hands-on exploration of point cloud data using external tools and resources. It should take 30 to 45 minutes to complete.

# References

[1] A. M. Treisman and G. Gelade, “A Feature-Integration of Attention,” *Cogn Psychol*, vol. 136, pp. 97–136, 1980, Accessed: Jul. 11, 2017\. [Online]. Available: http://www.sciencedirect.com/science/article/pii/0010028580900055

[2] F. Poux, “The Smart Point Cloud: Structuring 3D intelligent point data,” Doctoral Dissertation, Liège, 2019\. [Online]. Available: http://hdl.handle.net/2268/235520

[3] MSCI, “GICS® - Global Industry Classification Standard - MSCI.” Accessed: Oct. 06, 2023\. [Online]. Available: https://www.msci.com/our-solutions/indexes/gics

# Chapter 2\. Essentials for 3D Data Science: Resources and Software

The first strategic piece in a 3D data science project is ensuring proper access to the right resources and tools. This stage precedes setting up systems, processes, and methods that can scale and benefit from automation.

This chapter provides you with the essentials needed to lay robust foundations quickly: the fundamental knowledge resources, hardware recommendations for 3D Development, and Software solutions, as illustrated in [Figure 2-1](#ch02.xhtml_ch02_figure_1_1730139261424352).

![](assets/ch02_figure_1_1730139261424352.png)

###### Figure 2-1\. The Overall view of the 3D Data Science Starter Pack

Having that in hand makes moving to the programming aspects and data considerations far easier. So, what can you expect to find in this Chapter?

In the first section, we delve into the resources at your disposal that hold:

*   The essential mathematical concepts, including linear algebra, geometry, and calculus, which form the backbone of 3D data processing and analysis.

*   The essential principles of computer science, including data structures, algorithms, and programming, crucial for handling 3D data.

*   The specialized knowledge required to understand and manipulate 3D data formats and explore.

*   The key concepts of artificial intelligence and spatial AI that are useful for 3D Data Science.

These resources aim to help you gain an understanding of the critical concepts of 3D Data Science. This extends to established disciplines, methods, workflows, and industries that heavily benefit from its application.

###### Note

If you worry this is a bit much, I am here to reassure you. You do not need to understand every component of the 3D data science resources. I cover these topics in depth when necessary as chapters unfold, starting with the ins and outs of 3D Data Science.

The next stage is to examine your specific hardware setup. We need a computer to create 3D data tools. But what is the best configuration for your case, and how can you ensure an Agile setup for flexible 3D Development? These are relevant questions which I aim to answer in Section 2.

Finally, I’ve included a list of my recommended software for 3-D Reconstruction, 3D Processing, and 3D Visualization tasks.

###### Note

This book allows you to create 3D Data tools and solutions from scratch with Python. However, it is often a good practice to leverage existing software and algorithms to quickly iterate and test your ideas before going into extensive 3D coding. Thus, knowing which software (free to use) you can rely on is a great way to accelerate your learning curve.

It is now time to explore fundamental resources in 3D data science.

# 3D Data Science: Fundamental Resources

![A screenshot of a computer program Description automatically generated](assets/ch02_figure_2_1730139261424403.png)

This section details the essential concepts of 3D Data Science. Because this information forms the foundations for the rest of the book, it is a denser section than usual. If you’re already familiar with this material, feel free to page through it in order to quickly delineate the concepts and taxonomy that are going to be followed in this book. It may also be helpful to bookmark this section to refer to later if you want to strengthen your understanding of the building blocks for successful 3D data science projects.

## Mathematics

“That which is learned” is how Greek etymology views Mathematics. It is a beautiful way to discover the properties of abstract objects by using pure reasoning to prove them. Today, mathematics steers most of our scientific principles to the data branch. In this section, I delineate the branches of Mathematics that are very useful for creating powerful innovations using 3D data science.

When studied in the context of 3D Data Science, the five main mathematical concepts are linear algebra, Calculus, Statistics, Combinatronics, and Geometry. These concepts are used to represent 3D data, analyze it, and extract insights from it. While you do not need to hold a Ph.D. in Mathematics to follow along, it is recommended that you grasp some fundamentals.

I’ll provide brief coverage of these, but in particular, you’ll want to have a base understanding and proper resources on the following topics: combinatronics, statistics/probability, and linear algebra. Many resources exist on these topics, with varying mediums. While a strong foundation in mathematics is essential, I’ve done my best to filter out what is helpful to get a robust handle on 3D Data Science.

Once we work through some of the basics, I detail the mathematical branches that intersect with the other data science disciplines. For example, if we monitor how Mathematics and Computer Science intersect, we find (3D) Artificial Intelligence (AI). At the intersection of Mathematics and 3D Data Expertise, we have Geometry and Space. Figure 1- 4 shows how these topics relate to each other in the 3D data science space.

![A diagram of mathematics Description automatically generated](assets/ch02_figure_3_1730139261424430.png)

###### Figure 2-2\. Mathematics branches that are related to 3D Data Science

###### Note

In the interest of a better reading and learning experience, I’ve simplified some of the math concepts at this stage. Mathematics can be further decomposed or organized, and this level of detail is outside the scope of this chapter. As presented in [Figure 2-2](#ch02.xhtml_ch02_figure_3_1730139261424430), our current goal is to gain an understanding of how these complex topics intersect. This will act as a guiding compass along your journey.

### Statistics and Probability

Statistics and Probability are used in 3D Data Science to understand data and discover valuable insights and hidden patterns. They provide the mathematical framework for understanding uncertainty, making inferences, and extracting meaningful insights from data in nD space. These concepts form the backbone of various algorithms and models used extensively in 3D data analysis.

We could spend a lifetime studying Mathematics and still have room to learn—it is fascinating! However, in the interest of time and to ensure you are still a living human when you want to approach 3D Data Science, I selected seven of the most critical concepts to feel comfortable with—to a certain degree ([Figure 2-3](#ch02.xhtml_ch02_figure_4_1730139261424455)).

![A diagram of a distribution of graphs Description automatically generated with medium confidence](assets/ch02_figure_4_1730139261424455.png)

###### Figure 2-3\. The seven Statistical and Probability concepts to understand to use 3D Data Science better

Let me synthesize them to ensure a common language:

1.  Descriptive Statistics involves methods for summarizing and presenting data. It includes measures like mean, median, mode, variance, and standard deviation, which are vital for understanding the properties of 3D datasets.

2.  Data Distribution refers to how data is spread or distributed across different values or intervals. It describes the pattern or shape of the dataset, including the frequency of different values and their relationships to one another. Data distribution is crucial for making meaningful inferences and conducting statistical analyses.

3.  Probability distributions explain the chances of various outcomes in a random experiment. Gaining a deep understanding of distributions is essential when it comes to effectively modeling uncertainty in 3D data.

4.  Bayes’ Theorem, based on Bayesian probability, provides a framework for updating beliefs or probabilities based on new evidence. It’s essential for making decisions in uncertain environments.

5.  Central Limit Theorem: Essentially, this states that when independent random variables are summed together, regardless of their original distribution, the resulting distribution approximates a normal distribution. In the context of 3D data science, it is heavily used for testing hypotheses and inference.

6.  Hypothesis testing encompasses methods that produce information about a specific population from a sample. It is widely used in 3D data science to validate assumptions and draw conclusions.

7.  Estimation or Statistical Inference in statistics refers to using sample data to make informed guesses or predictions about population parameters. It involves employing statistical methods to compute point estimates (single values) or interval estimates (ranges of values) that are likely to capture the true but unknown characteristics of the population. It’s vital for predicting 3D outcomes based on given inputs (E.g., Regression problems).

To ensure you receive adequate guidance, I have compiled a list of my preferred resources on the subject below.

###### Note

It is tough to be exhaustive when it comes to curating resources. Therefore, I limited myself to providing you with free resources. I included three mediums to suit best your learning affinity: books, videos, and articles. Again, these are my recommendations to complement the knowledge of this book at no additional cost, but know that there are lovely resources outside of these, for example, within the O’Reilly collection ([Essential Math for AI](https://learning.oreilly.com/library/view/essential-math-for/9781098107628/) and [Essential Math for Data Science](https://www.oreilly.com/library/view/essential-math-for/9781098102920/)).

Table 2-1\. - 1 Probability and Statistics: Main Resources

| Medium | Resource |
| --- | --- |
| Books | [Think Stats: Probability and Statistics](https://greenteapress.com/thinkstats/thinkstats.pdf)by Allen B.Downey – GreenTeaPressLearning probability and statistics can be tricky without practical application. This book provides a unique approach focused on fundamental concepts and hands-on exercises using Python, making it an excellent resource for beginners. |
| Videos / Courses | [Statistics and Probability Course – Khan Academy](https://www.khanacademy.org/math/statistics-probability)Khan Academy offers an extensive collection of educational resources on statistics and probability to understand these essential topics comprehensively. The tutorials are presented in an accessible and engaging format, often featuring real-world examples to illustrate the application of statistical concepts. |
| Articles | Stat Trek: [Descriptive Statistics](https://stattrek.com/statistics/descriptive-statistics.aspx) Investopedia: [Probability Distribution](https://www.investopedia.com/terms/p/probabilitydistribution.asp) Towards Data Science: [Bayesian Methods](https://towardsdatascience.com/tagged/bayesian) Stat Trek: [Hypothesis Testing](https://stattrek.com/hypothesis-test/hypothesis-testing.aspx) |

###### Warning

It is perfectly okay to dive head-on into the material and teachings of this book, even if you are not a skilled mathematician. Just know that if you feel constrained by your understanding at any point, you can fall back on the available resources.

### Linear Algebra

Now, let’s delve into the fascinating world of Linear Algebra. This field of study focuses on the fundamental concepts of Mathematics, including vectors, vector spaces, and linear transformations. It is extensively utilized in the field of 3D data science, offering the necessary mathematical tools for representing, manipulating, and examining three-dimensional data structures. Specifically, clearly understanding vector/matrix/tensor operations forms the basis for many 3D operations and computations. Indeed, the datasets that we are dealing with are often represented as a matrix from which linear algebra derives data processing pipelines. If I had to select the minimal subset of topics to comprehend, I would make sure you have the following rightly handheld:

1.  Vector Spaces and Vectors provide the framework for understanding and working with vectors, which is essential in representing points, directions, and velocities in three-dimensional space. 

2.  Matrices are fundamental in representing linear transformations from datasets, which are commonly used in 3D transformations, such as translations and rotations. Determinants are used to determine matrices’ properties, such as invertibility. They are essential in solving systems of linear equations and in calculating volumes of parallelepipeds in three-dimensional space.

3.  Vector Operations include addition, subtraction, dot product, and cross product. These operations are fundamental in performing computations and transformations in 3D space.

4.  Linear Equations, a crucial aspect of linear algebra, are not just theoretical concepts but are essential for solving real-world problems in 3D data science. They are crucial for tasks like solving unknown variables in 3D data problems. Indeed, many real-world situations can be translated into linear equations and converted into a matrix structure.

5.  Eigenvalues and Eigenvectors play a central role in understanding the behavior of linear transformations. They are used in various applications, including 3D data feature extraction and analysis.

6.  Coordinate Systems, including Cartesian, cylindrical, and spherical coordinates, are not just additional information but are essential for representing and interpreting 3D data. Understanding them is crucial for creating links between various ways of representing datasets, making them a key aspect of 3D data science.

All these mathematical foundations serve many operations in 3D Data Science. They especially touch on Geometry, 3D Data Processing, and 3D Machine Learning. They are used extensively in tasks like transformation, projection, and optimization of three-dimensional data. To make sure you have proper resources, I’ve curated a selection of e relevant resources on the topic in Table 2-2:

| Medium | Resource |
| --- | --- |
| Books | [Practical Linear Algebra for Data Science: From Core Concepts to Applications Using Python](https://learning.oreilly.com/library/view/practical-linear-algebra/9781098120603/)Mike X. Cohen, O’ReillyThis book provides a comprehensive understanding of linear algebra concepts, specifically in Python, and its applications in data science. With the knowledge gained from this book, you will be equipped to implement and adapt various modern methods of analysis and algorithms effectively. |
| Videos / Courses | [Linear Algebra, Khan Academy](https://www.khanacademy.org/math/linear-algebra)Alternative: 3Blue1Brown: [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) |
| Articles |  
*   Purplemath: [Solving Systems of Linear Equations](https://www.purplemath.com/modules/syslins.htm)
*   MIT OpenCourseWare: [Linear Algebra](https://ocw.mit.edu/courses/mathematics/18-06sc-linear-algebra-fall-2011/index.htm)
*   Paul’s Online Math Notes: [Systems of Equations](http://tutorial.math.lamar.edu/Classes/Alg/Alg.aspx)
*   Math Is Fun: [Eigenvalues and Eigenvectors](https://www.mathsisfun.com/algebra/eigenvalue.xhtml)
*   Math Warehouse: [Vector Operations](https://www.mathwarehouse.com/algebra/vectors/)

 |

### Combinatronics

This branch of mathematics deals with specific aspects of counting, arranging, and organizing objects. In the context of 3D data science, combinatorics is very useful for permutation-based feature engineering, spatial arrangement analysis, and optimization of three-dimensional structures. In this book, I focus on one specific concept: Graph Theory. Graph theory deals with networks of interconnected nodes. In 3D data science, it is used to model relationships between points, vertices, or voxels in three-dimensional space. This is not mandatory per se, but it opens up many possibilities that we are exploring in this book. Table 2-3 provides a small curation of resources on Graph Theory.

| Medium | Resource |
| --- | --- |
| Books | [Introduction to Graph Theory](https://books.google.gg/)De. Richard, J. Trudeau |
| Videos / Courses | YouTube: [Graph Theory Explained](https://www.youtube.com/watch?v=09b2Lm4XKtc) |
| Articles | Stanford University: [Graph Theory Notes](https://web.stanford.edu/class/cs97si/) |

### Calculus / Analysis

Calculus is heavily used in 3D data science, especially in 3D machine learning experiments. For example, it permits the definition of cost functions used in algorithms to reach their objective. Calculus and 3D machine learning are foundational branches of mathematics and provide the tools needed to understand and manipulate continuous functions, which are at play in many aspects of data analysis, visualization, and modeling in three-dimensional space. Here are eight useful concepts you should understand:

1.  Differentiation: the process of finding the rate at which a function changes. In 3D data science, this is essential for tasks like optimization, where you must find a function’s minimum or maximum.

2.  Integration: The procedure for determining the area beneath a curve or the aggregation of a number. It is used in tasks like computing volumes, centroids, and other measures related to 3D objects.

3.  Partial Differentiation: A method for finding the change rate of functions of multiple variables. It’s crucial to understand how functions behave in three-dimensional space.

4.  Multiple Integrals: these extend the concept of integration to functions of multiple variables. They are used in various applications, including calculating volumes and surface areas of 3D objects.

5.  Vector Calculus: this focuses on the differentiation and integration of vector-valued functions. It’s indispensable for describing and analyzing motion and flow in 3D space.

6.  Gradient, Divergence, and Convergence: These notions are essential in vector calculus and are pivotal for comprehending the dynamics of vector fields in three dimensions.

7.  Line and Surface Integrals: These integrals are essential in physics and engineering applications, especially in fields like electromagnetism and fluid dynamics.

8.  Differential Equations: These are used to model dynamic systems in 3D data science. They are crucial for understanding how variables change over time or in response to other factors.

Table 2-X provides a few resources.

| Medium | Resource |
| --- | --- |
| Books | [Calculus](https://www.stewartcalculus.com/)James Stewart |
| Videos / Courses | Khan Academy: [Integral Calculus](https://www.khanacademy.org/math/integral-calculus) |
| Articles | Interactive Mathematics: [Integration](https://www.intmath.com/integration/index.php) |

## Computer Science

In modern society, Computer Science (CS) is a major field that impacts how our society functions. It is comprised of the study of computers and computational systems. It is proof of the power of ideas and how these ideas, through research, innovation, and product cycles, shape the current functioning of our societies. When it comes to 3D Data Science, three families are important to grasp: the core concepts, the CS concepts used in 3D Machine Learning, and the CS concepts used heavily in 3D Data Processing ([Figure 2-4](#ch02.xhtml_ch02_figure_5_1730139261424487)).

![A diagram of a computer science Description automatically generated](assets/ch02_figure_5_1730139261424487.png)

###### Figure 2-4\. Computer Science and its branches that unlock 3D Data Science. As you can see, we have blue areas that relate to 3D AI. Red is the intersection with 3D Expertise (3D Data Processing), which leaves purple concepts that are mostly purely Computer Science disciplines.

For the rest of this section, we’ll focus on the core concepts of computer science, and I’ll share essential resources that can help you. The remaining branches (scientific computing, computer graphics, artificial intelligence, mathematical foundations, theory of computation, computer vision, algorithms, data structure, AR, VR, and Immersive Visualization) are part of this book’s main learning outcomes and are detailed in subsequent chapters.

Core computer science concepts are intertwined with 3D Data Science Projects and have many applications ([Figure 2-5](#ch02.xhtml_ch02_figure_6_1730139261424507)). Therefore, understanding what lies beneath the hood gives us an edge when designing 3D Systems.

![A diagram of a computer science Description automatically generated](assets/ch02_figure_6_1730139261424507.png)

###### Figure 2-5\. Scope of the Core Concepts of Computer Science.

###### Note

If you do not wish to pursue the 3D Developer or 3D Expert persona, most of the concepts here are not especially needed. On the contrary, if you are on the track to be a fully-fledged 3D Developer or 3D Expert, then it would be best to be aware of the core concepts.

Let’s explore these concepts a bit further.

Soft computing is a field that deals with approximate reasoning, learning, and optimization. It’s especially valuable in 3D data science for tasks where exact solutions are difficult to obtain. This includes tasks like image recognition, object segmentation, and 3D modeling, where uncertainty and imprecision are common. In 3D data science, soft computing techniques like fuzzy logic can be used for tasks like object recognition. Fuzzy logic allows for reasoning with imprecise or uncertain information, which is crucial when identifying objects in noisy or complex 3D environments. For example, in a 3D point cloud, fuzzy logic can help classify points that are on the border of multiple objects.

I would define Software Engineering as the discipline of designing, developing, and maintaining software systems. In 3D data science, robust software engineering practices are crucial for building scalable, efficient, and maintainable applications. This is particularly important in handling large-scale 3D datasets and complex algorithms for the 3D Engineer personas. Consider a 3D reconstruction application that takes multiple 2D images and creates a 3D model. Effective software engineering ensures that the application is modular, allowing for easy integration of different algorithms for image processing, feature extraction, and triangulation. Additionally, it should be designed to handle large datasets efficiently, ensuring that the reconstruction process is both accurate and timely.

Computer Architecture is a branch that targets the organization of computer systems, including processors, memory, and input/output systems. In 3D data science, understanding computer architecture helps optimize algorithms and applications for specific hardware configurations, improving performance for tasks like real-time 3D rendering. Let me illustrate a bit. For 3D rendering, knowledge of the underlying computer architecture is nice to have. By optimizing algorithms to leverage the parallel processing capabilities of GPUs (Graphics Processing Units), you can significantly accelerate the rendering of complex 3D scenes. Understanding cache hierarchies and memory access patterns also plays a critical role in improving performance.

Concurrent/Parallel/Distributed Systems is concerned with a specific aspect that deals with managing multiple tasks that run simultaneously. In 3D Data Science, these concepts are essential for tasks like real-time rendering, simulations, and processing large-scale 3D datasets. Let us consider a system that performs real-time analysis of 3D sensor data to detect cars. By utilizing parallel processing, different parts of the 3D scene can be processed simultaneously, significantly improving the speed of object recognition, which is important when we drive fast. In distributed systems, multiple computers can work together to process large 3D datasets, allowing for more complex analyses and simulations.

Databases are crucial for storing, querying, and retrieving structured information. In 3D data science, databases play an evident role in managing and querying large volumes of 3D data, which is common in applications like medical imaging, geospatial analysis, and computer-aided design. In medical imaging, a database can store 3D images from different patients.

Using database queries, it is possible to retrieve specific types of images (e.g., MRI scans of the brain) or perform analyses on aggregated data (e.g., statistical studies on a large set of patient scans). Properly indexing and organizing the database is critical for efficient data retrieval and analysis.

Finally, in programming, especially in Python, several key concepts are fundamental for building a strong foundation. Here are some of the most important ones:

Variables and Data Types

Understanding how to declare, assign, and work with different types of data (integers, floats, strings) is fundamental to programming.

Control Structures

This includes loops (for, while) and conditional statements (if, else, elif). These allow you to control the flow of execution in your program.

Functions

Functions allow you to group blocks of code that can be reused. Learning to define, call, and work with functions is crucial for writing modular and maintainable code.

Data Structures

It is essential to understand data structures like lists, dictionaries, tuples, and sets and how to manipulate and access data within them.

Algorithms

Learning fundamental algorithms like sorting and searching is crucial for solving problems efficiently.

Object-Oriented Programming (OOP)

In OOP, you organize code around objects and their interactions. This involves classes, objects, inheritance, polymorphism, and encapsulation.

Error Handling

For robust and reliable code, it is important to know how to handle exceptions and errors gracefully.

File Handling

Many applications commonly involve working with files and file systems, including reading and writing data to files.

Libraries and Modules

It is essential to understand how to use libraries and modules to extend Python’s capabilities.

On top of that, choosing the right programming language is a pivotal decision. Python has emerged as a first-hand language for numerous compelling reasons that are difficult to overlook. Python’s popularity stems from its breadth, readability, and extensive collection of libraries and tools tailored to the task at hand in the field of 3D data science. Libraries like NumPy, SciPy, Pandas, and Matplotlib provide robust support for numerical operations, data manipulation, and visualization—core tasks in 3D data science. Moreover, Python’s simplicity and clean syntax make it accessible to both beginners and experienced programmers, facilitating rapid development and experimentation. Now, here is my take on how this is fair against other languages.

1.  Matlab has long been a staple in scientific and engineering fields, including 3D data science. It excels in matrix operations, making it valuable for tasks like image processing and signal analysis. However, it’s a proprietary language, and licensing costs can be prohibitive. Python’s open-source nature, coupled with libraries like NumPy and SciPy, offers a cost-effective alternative without compromising functionality.

2.  R, among other things, is a programming language used for statistical computing and science. It finds extensive use in data analysis and visualization, making it a strong contender for certain aspects of 3D data science. However, Python’s broader applicability, coupled with its dominance in machine learning and deep learning libraries (e.g., TensorFlow, PyTorch), gives it an edge in the rapidly evolving field of 3D deep learning.

3.  Java and C++ are robust, high-performance languages commonly used in software development, including applications involving 3D graphics and simulations. They offer fine-grained control over system resources, making them suitable for tasks like game development or high-performance computing. However, their steeper learning curve and verbosity may make them less ideal for rapid prototyping and exploratory data analysis, which are crucial in 3D data science.

## 3D Data Expertise

3D Data Science requires expertise in 3D data. This includes knowledge of the different types of 3D data, how to acquire it, and how to represent it. In order to be exhaustive, I designed below the major areas that are heavily used in 3D Data Science. As opposed to Mathematics and Computer Science, there is a lack of resources on the subject. Therefore, most of the elements are covered in this book, which hopefully will act as your reference book on these topics (among other things).

![A diagram of data processing Description automatically generated](assets/ch02_figure_7_1730139261424525.png)

###### Figure 2-6\. 3D Data Expertise and 3D Data Science Concepts covered in this book.

Again, there are three families that I distinguish, as shown in [Figure 2-6](#ch02.xhtml_ch02_figure_7_1730139261424525).

First, we consider the areas that are heavily used at the intersection with Mathematics, i.e., Geometry and Space concepts. We find geometric feature engineering and spatial algorithms. These concepts are used throughout the lifecycle of the 3D Data Science Project and are covered in depth in this book.

Then, at the other intersection of the Venn Diagram, we find elements that help 3D Data Processing workflows, such as 3D Data Management, Big Data, Semantics / Metadata, and 3D Data Integration. Again, the idea is to be able to handle the specificities of 3D datasets with the scope of data processing workflow that leverages several Computer Science concepts (Computer Graphics, Computer Vision, Algorithms and Data Structures, AR, VR, and Immersive Visualization).

Finally, we are left with the core concepts of 3D Data Expertise, i.e., laying the foundation for 3D Data from its generation to its quality, security, and management.

The last branch that we need to clarify is found at the intersection of Mathematics and Computer Science: Artificial Intelligence for 3D. What should we keep in this branch?

## Artificial Intelligence (AI) for 3D

The field of AI covers a broad spectrum of concepts and techniques. It is a highly active and exciting field, which may cause the “Fear of Missing Out” syndrome. Indeed, every week, we see new architectures or AI Solutions as part of a research endeavor or startup. My goal here is to make sure that you have a high-level overview of where each tech plays so that when we move on leveraging AI in this book, you know which specialization to learn from. The circles below showcase the three main AI specialization specializations (Machine Learning, Deep Learning, and Generative AI) with some examples of known solutions.

![A diagram of a machine learning Description automatically generated](assets/ch02_figure_8_1730139261424561.png)

To begin your journey in 3D Data Science, I have meticulously compiled a list of 18 concepts that are going to be useful, i.e. knowing what it stands for will ensure we are structured in our learning:

1.  Supervised Learning entails instructing an algorithm using a dataset that contains labels. We are able to match input data with their corresponding labeled outputs. The ultimate objective is to acquire knowledge on establishing a correlation between the given inputs and desired outputs.

2.  Unsupervised Learning: Training on unlabeled data is a key aspect of unsupervised learning. The algorithm needs to identify patterns or structures within the data without any explicit guidance.

3.  What is commonly referred to as semi-supervised learning involves combining elements of both supervised and unsupervised approaches. Essentially, a model is trained using a combination of labeled and unlabeled data. It seeks to harness the advantages of utilizing labeled data while simultaneously extracting insights from the unlabeled portion.

4.  Reinforcement Learning: The idea behind reinforcement learning is centered on the dynamic interplay between an agent and its surrounding environment. In this scenario, the agent is provided with either “rewards” or “penalties” based on its actions. It then learns to select the optimal action set to maximize the cumulative rewards over time.

5.  Regression is a unique form of supervised learning approach. Our objective is to forecast a continuous target variable. It is commonly employed when the result is a numerical value.

6.  Classification is a form of supervised learning where the aim is to predict a discrete label or category for each input instance. It involves making predictions based on available data.

7.  Clustering is an intriguing unsupervised learning task that revolves around grouping similar data points, taking into account their characteristics or features. It’s a sophisticated procedure that demands meticulous analysis and a deep comprehension of the data. By recognizing patterns and similarities, valuable insights can be gained, leading to informed decision-making.

8.  Dimensionality Reduction: If you’re familiar with the challenge of dealing with high-dimensional data, then you’re likely aware of the concept of dimensionality reduction. The objective is to decrease the number of features in the dataset while retaining the essential characteristics.

9.  Ensemble Methods: Combining multiple models to enhance overall performance is a common practice in the field. Typical techniques involve Bagging (such as Random Forest), Boosting (such as AdaBoost), and Stacking.

10.  Artificial neural networks are, in certain respects, modeled after the intricate operations of the human brain. These networks consist of interconnected nodes, organized in layers, and possess the impressive capability to learn complex patterns within data.

11.  Deep learning involves training neural networks with multiple hidden layers. These networks can grasp intricate and layered data representations.

12.  Convolutional Neural Networks (CNNs) excel at processing grid-like data, such as images (and voxels). They are a specialized type of neural network with remarkable capabilities. Specialized layers, known as convolutional layers, are utilized for feature extraction.

13.  Recurrent Neural Networks (RNNs) are specialized artificial neural networks that excel at processing data sequences. These techniques are frequently and conventionally utilized in tasks such as time series analysis and language modeling.

14.  Natural Language Processing (NLP) is a field that focuses on creating algorithms and models to comprehend and manipulate human language. It empowers various applications such as sentiment analysis, translation, and chatbots.

15.  Transfer Learning: I find transfer learning to be quite fascinating. I aim to train a model on a specific task or dataset and then utilize this pre-trained model as a foundation for another related task. This can significantly accelerate training time and improve performance, especially in situations when labeled data is limited.

16.  The concept of bias-variance Tradeoff: A crucial concept in machine learning is the delicate balance between overfitting (excessive variance) and underfitting (excessive bias) in a model.

17.  Evaluation Metrics: These metrics assess the efficacy of a machine learning model. Some commonly used metrics in data science include accuracy, precision, recall, F1-score, and mean squared error.

18.  Understanding Hyperparameters and Hyperparameter Tuning: Hyperparameters play a crucial role in the training process and need to be set before the actual learning takes place. They are not derived from the data itself. Hyperparameter tuning entails discovering the most suitable combination of hyperparameters for a given model and task.

In the context of this book, we are interested in how these can be used for 3D datasets and 3D data science. The next chapters cover this in depth. Therefore, at this stage, I only recommend the machine learning and deep learning resources gathered below.

| Medium | Resource |
| --- | --- |
| Books | [Hands-on Machine Learning With Scikit-learn, Keras, and Tensorflow](https://www.oreilly.com/library/view/hands-on-machine-learning/9781492032632/) by Aurélien Géron |
| Videos / Courses | [Machine Learning](https://www.coursera.org/specializations/machine-learning-introduction?utm_medium=sem&utm_source=gg&utm_campaign=B2C_EMEA_machine-learning-introduction_stanford_FTCOF_specializations_country-GB-country-UK&campaignid=20618093241&adgroupid=154356232316&device=c&keyword=ai%20ml%20course&matchtype=b&network=g&devicemodel=&adposition=&creativeid=676222483357&hide_mobile_promo&gclid=CjwKCAiAu9yqBhBmEiwAHTx5pwSfJUconZjACjXT4FmAjrfwAQ88YA8AocvY369SGIrfQqN6YRe6jxoCYgIQAvD_BwE) by Andrew NG |
| Articles | [Machine Learning Algorithms](https://www.khanacademy.org/computing/ap-computer-science-principles/data-analysis-101/x2d2f703b37b450a3:machine-learning-and-bias/a/machine-learning-algorithms) (Khan Academy) |

At this stage, we have reviewed all the essential concepts and resources that we use for 3D Data Science. To ensure you do not fall into the trap, there is no need to know all the above references by heart. However, they should be your favorite resources if you feel stuck when you move along the learning journey.

Now, we can investigate some hardware recommendations for 3D.

# Hardware Recommendations for 3D

![A screenshot of a computer program Description automatically generated](assets/ch02_figure_9_1730139261424583.png)

Relying solely on Python is actually feasible for 3D Data Science. However, when we move to creating working solutions, especially in production, we need to integrate our new developments into a wider ecosystem of software and tools. On top of that, during the design phase, it is usually a great idea to leverage existing software functions to speed up the time to analyze and assess how good our approach is.

Luckily, we have the opportunity to use open-source software, which was developed with some primary goals in mind.

But first, we need to identify the key components of a computing system to make sure that we are set for the next five years.

## Local 3D Development

The hardware configuration serves as the bedrock upon which we can develop our 3D Data Science Projects. Thus, a judiciously chosen hardware setup not only expedites computations but also unlocks the full potential of handling large datasets. Let us unravel the key components and considerations for an optimal hardware configuration tailored to the demands of 3D data Science.

![A diagram of a computer hardware system Description automatically generated with medium confidence](assets/ch02_figure_10_1730139261424600.png)

###### Figure 2-7\. The Hardware Recommendations

### Multi-Core Central Processing Unit

GPUs, or Graphics Processing Units, play a pivotal role in accelerating complex computations inherent in 3D data science tasks such as rendering, simulations, and deep learning. I recommend a high-end GPU with parallel processing capabilities, like GeForce RTX 4060+ Series.

### RAM (Random Access Memory)

As 3D datasets are often substantial in size, ample RAM is essential to ensure smooth loading and manipulation of volumetric data during analysis and modeling. I advise having a minimum of 16GB of RAM, which is advisable for handling moderate-sized 3D datasets, while more extensive datasets may necessitate 64GB or higher.

### Graphical Processing Unit (GPU)

A robust CPU, or Central Processing Unit, is fundamental for overall system performance, aiding tasks such as data preprocessing, feature extraction, and mesh processing. There, I recommend you opt for a multi-core processor which can get high clock speeds. CPUs like Intel’s Core i9 or AMD’s Ryzen 9 series provide a balance of multiple cores and high frequencies.

### Storage Configuration

Due to the magnitude of 3D information, storage velocity is essential for effective data retrieval and processing. Solid-state Drives (SSDs) significantly enhance read and write speeds. Thus, a combination of a fast NVMe SSD (E.g., 2 Tb) for the operating system and frequently accessed data, coupled with a larger capacity HDD or SSD for long-term storage (E.g., 5 Tb), provides an optimal balance.

### High-Resolution Monitors

Given the visual nature of 3D data science, high-resolution monitors with color accuracy are crucial for precise visualization and analysis. There, opt for a 4K monitor with good color reproduction capabilities or multiple monitors for enhanced workspace flexibility.

### Cluster Computing for Large Datasets

For handling extensive datasets, cluster computing using multiple interconnected machines can distribute computations, enabling scalability. Deploying a cluster with high-speed interconnects coupled with load balancing mechanisms can handle large-scale 3D data processing efficiently. This Cluster is either part of your company policies or accessible via cloud solutions. As it is hard to be specific with the prime solution, let me detail openly available Cloud Solutions.

## Cloud Computing

In simple terms, the word ‘Cloud’ refers to the Internet, and ‘Cloud computing’ targets a set of computing services over the internet. The main trigger is that it enables users to rent physical data servers, databases, storage, and computing power from cloud providers with a pay-as-you-go payment model. In some cases, cloud providers also offer software and analytics services on the cloud. Cloud computing has three main characteristics being services, tasks and characteristics as illustrated below:

![A screenshot of a computer Description automatically generated](assets/ch02_figure_11_1730139261424617.png)

###### Figure 2-8\. Cloud Computing Main Components

To better understand how to get started with Cloud Computing, let me detail the three main branches.

### Services

The cloud computing industry is full of jargon and technical terms that can be overwhelming to beginners. However, there are some basic terms that everyone should be familiar with in order to understand the developments and future trends in this field. Let’s take a look at them below.

XaaS (Anything-as-a-Service)

Xaas is a term that refers to any cloud-enabled service available over the Internet. It is sometimes called “everything-as-a-service” and includes services such as SaaS, DaaS, PaaS, and IaaS.

Software-as-a-Service (SaaS)

Saas is a type of cloud computing where software applications are hosted on remote servers owned and operated by someone else. A popular example of SaaS is Google Docs, an online word processor that runs in a cloud environment. SaaS offers many benefits, including instant access to applications, accessibility from any device connected to the internet, and secure data storage in the cloud.

Platform-as-a-Service (PaaS)

Paas is a cloud-based environment that provides everything needed to support the development and deployment of cloud-based applications. In that scenario, developers can start building and then deploy applications without having to buy specialized hardware, software, or hosting services. The main advantage of Paas is that you cut down the time for deploying applications while potentially reducing and abstracting complex topics of the underlying infrastructure.

Infrastructure-as-a-Service (IaaS)

Iaas provides basic infrastructure services to what I would call end-users. These services include physical and virtual machines, networking, and storage. IaaS replaces internally managed data centers, offering organizations more flexibility and cost savings.

The choice of one of the service models then allows us to leverage a set of specific tasks, of which we are interested in three main ones.

### Tasks

In the realm of cloud computing, three essential components — Compute, Storage, and Databases — form the foundational infrastructure. Let’s explore these key tasks and their roles in the seamless functioning of cloud systems.

Compute

At the heart of cloud computing lies the Compute task. It acts as the processing hub, utilizing virtual machines to convert raw data into actionable insights. This task is instrumental in executing applications, running algorithms, and handling diverse workloads. The elasticity of cloud-based compute resources allows for dynamic scaling based on varying workloads, providing flexibility and efficiency.

Storage

Storage is a crucial aspect of cloud computing, serving as the repository for diverse data types. Cloud Storage solutions offer scalability and reliability, accommodating structured databases to unstructured multimedia. Through features like object storage and block storage, cloud platforms ensure data durability, accessibility, and flexibility, contributing to data preservation.

Databases

Databases play a pivotal role in structuring and managing information within the cloud ecosystem. Cloud-based database solutions offer various options, including relational and NoSQL databases. This task involves organizing data efficiently to support seamless querying, indexing, and transaction processing, contributing to the effective management of structured information.

While computing, storage, and databases operate as distinct components, their collaborative synergy is where the true power of cloud computing emerges. Compute leverages stored data from Storage, and Databases provide structured information management, collectively creating a dynamic and responsive cloud environment. The integration of these tasks ensures that cloud platforms offer a comprehensive ecosystem where computation, storage, and structured data management converge seamlessly.

### Characteristics

Virtualization

Virtualization is the fundamental technology that powers cloud computing. It provides flexibility, elasticity, ease of management, and scaling in any cloud environment. The virtual machine is the unit that offers hardware independence and portability, which makes it easier to manage resources.

Cost

With cloud computing, you only pay for the resources you use. This pay-as-you-go model eliminates capital expenses such as buying hardware and software or managing on-site infrastructure. Depending on the use case, a non-premise solution might be more cost-efficient in some cases.

Reliability

Building reliability in your environment can be very costly. However, many cloud providers already have multiple locations set up, so if you use their services, you can instantly add reliability to your environment. You may have to request to have your service use multiple locations, but at least it’s an option.

Speed

Cloud computing provides immediate access to ready-to-go cloud resources. It allows for on-demand resourcing and fast setup times. Services can be deployed in minutes.

Performance

Performance in cloud systems is constantly being measured and monitored. If performance falls below a certain level, the systems can automatically adjust to provide more capacity. The presence of a service-level agreement (SLA) is also a benefit, guaranteeing a certain level of performance. If that level is not met, the service provider must generally meet some level of restitution.

Scalability

Cloud computing allows you to add and remove resources as you need them easily. For instance, an e-commerce site may need more resources during peak times. Cloud computing enables you to scale resources as necessary.

Agility

Cloud environments can offer great agility. It enables you to easily re-appropriate resources when needed. This allows you to add resources to systems that need them and take them away from systems that don’t. You can also easily add systems to expand your capacity.

Security

Cloud computing provides secure storage and management of your data. An external party is responsible for security. Cloud computing is becoming more and more secure. In some cases, a non-premise solution might be preferred, depending on the use case.

### Industry Platforms

Did you know that 3D data science and cloud computing are not just for big corporations with deep pockets? Even smaller companies can benefit from these technologies, which help them store and analyze large amounts of data without breaking the bank. Finding and accessing the data can be a real challenge, too. Without cloud computing, smaller companies would have to store data on local servers and transfer it manually every time a Data Scientist needed to analyze it. Luckily, cloud computing makes it easy for small companies to access big data, democratizing data and making it available to everyone.

There are three main providers of such infrastructures. The First one is Amazon Web Services ( Amazon). They offer cloud computing platforms for a lot of usage, which 3D data science can leverage. It is one of the most popular platforms and provides several products that could be useful for either computing, storage, or database needs. Then, we find Google Cloud, another cloud computing platform provided by Google. It offers similar solutions to the tasks at hand. Finally, we see Microsoft Azure, another popular cloud computing platform created by Microsoft.

Now that we have a better understanding of what we need to invest in to get started, let’s look at my favorite open-source solutions to complement your journey.

# Essential Software and Tools for 3D

![A screenshot of a software program Description automatically generated](assets/ch02_figure_12_1730139261424638.png)

Choosing the right software stack and tools is really an accelerator towards 3D innovations. While cloud-based solutions offer convenience, a local setup often provides greater control, performance, and privacy. This is why I took the position to offer you a completely local experience that makes it possible to work offline with little to no dependency on large infrastructures. By setting up your 3D software environment on your machine, you gain the flexibility to customize your workflow, ensure data security, and optimize performance based on your specific needs.

###### Note

While Python is a powerful language for 3D data science, I recommend starting with specialized 3D modeling and visualization tools to gain a solid understanding of the fundamentals. Once you have a strong foundation, you can gradually incorporate Python and its libraries to enhance your workflow and tackle more complex tasks.

A robust 3D data science toolkit typically involves a combination of open-source software and specialized tools. This approach fosters interoperability and simplicity, allowing you to tailor your 3D Data Science workflow to the specific tasks at hand. I decided to cover free-to-use software that I categorize into three families: 3D Reconstruction Software, 3D Processing Software, and 3D Visualization Software.

## 3D Reconstruction Software

Now that we have explored the fundamentals of 3D data let’s delve into the world of 3D reconstruction software. These powerful tools can transform seemingly ordinary photos or scans into stunningly detailed 3D models.

### Reality Capture

RealityCapture is a software that specializes in creating 3D models from photographs and laser scans. Unlike traditional modeling techniques, RealityCapture doesn’t require users to be experts in 3D sculpting or design. Instead, it utilizes a process called photogrammetry, automatically analyzing and piecing together pictures or scans to build a realistic digital replica.

This renders it an invaluable instrument across many domains, from architects conserving historical edifices to game developers creating immersive virtual environments.

However, RealityCapture does have limitations. While it automates much of the process, users still need to capture high-quality images or scans for optimal results. Additionally, the software’s processing power scales directly with the complexity of the project. So, creating intricate models with a vast amount of detail can take significant time and computing resources.

###### Warning

I am cautious with product placement and genuinely believe in objective testing. I do not wish to endorse solutions but provide explicit information and knowledge to guide users to make informed decisions. Therefore, I want to state that out of all the Photogrammetry solutions out there, Reality Capture is excellent for some things, but other solutions are better for others. Classical candidates include Metashape (Agisoft), iTwins (Bentley Systems), 3D Zephyr, Pix4D, etc.

You can directly download Reality capture with this [provided link](https://www.capturingreality.com/). Once the program is installed, you can follow any online tutorials and discussions that help get started with Reality Capture.

![A group of triangles flying in the sky Description automatically generated](assets/ch02_figure_13_1730139261424657.png)

###### Figure 2-9\. Point cloud and camera positions. Top view (Left); Side view (Right).

Reality Capture and photogrammetry can be quite efficient and surprisingly straightforward, even for non-experts in the field.

### Meshroom

Meshroom is a 3D reconstruction software that can be downloaded at this address: [*https://alicevision.org/*](https://alicevision.org/). Unlike some commercial programs, Meshroom is completely free and open-source. This makes it accessible to hobbyists and educators, while its underlying framework, AliceVision, offers a powerful toolkit for researchers and developers. Meshroom’s interface allows users to build a workflow by connecting different processing nodes. This provides flexibility for customizing the reconstruction process to specific needs.

![A screenshot of a computer Description automatically generated](assets/ch02_figure_14_1730139261424675.png)

###### Figure 2-10\. The Workflows with the nodes in Meshroom.

However, this freedom can be overwhelming for novices, and achieving high-quality results often requires some experimentation and understanding of the underlying 3D reconstruction techniques. Additionally, while Meshroom can handle large datasets, its reliance on powerful graphics cards can limit its accessibility for users with less robust computer systems

### PostShot

Postshot ([*https://www.jawset.com/*](https://www.jawset.com/)) is a cutting-edge software that empowers users to create radiance fields from a set of input images.

###### Note

Radiance fields are powerful representations of a scene that capture not only the color but also the depth and lighting information, providing a rich and immersive experience.

One of Postshot’s key advantages is its user-friendly interface, which simplifies the process of creating radiance fields, making it accessible to users of all skill levels. The software leverages advanced algorithms like NeRF and Gaussian Splatting, ensuring fast and memory-efficient training, even with large datasets. Additionally, Postshot prioritizes user privacy by processing all data locally on the user’s device, eliminating the need for cloud-based solutions.

![A computer screen shot of a desk Description automatically generated](assets/ch02_figure_15_1730139261424694.png)

Postshot seamlessly integrates with popular digital content creation tools like Adobe After Effects, allowing users to incorporate radiance fields into their projects easily. This integration expands the possibilities for creating immersive and interactive experiences.

The applications of Postshot are diverse, ranging from 3D scene reconstruction to product visualization, virtual and augmented reality, and animation and visual effects. By capturing the essence of real-world environments, showcasing products in a dynamic 3D environment, creating immersive virtual experiences, and generating realistic animations, Postshot offers a wide range of creative possibilities.

Thus, Postshot is a valuable tool for researchers, artists, and professionals working with 3D data. Its ease of use, efficient algorithms, and local processing capabilities make it a powerful choice for creating high-quality radiance fields.

## 3D Data Processing Software

3D data processing software is a specialized suite of tools designed to handle, analyze, and manipulate three-dimensional (3D) data (point clouds, meshes, and volumetric data), which are commonly generated by 3D scanners, cameras, simulations, and 3D Reconstruction software.

### CloudCompare (Point Cloud Processing)

CloudCompare ([*https://cloudcompare.org*](https://cloudcompare.org)) stands out as free and open-source software that specifically processes, edits, and analyzes 3D point cloud data. Unlike some reconstruction software that focus on creating final models, CloudCompare empowers users to delve deeper into 3D data processing for various tasks like registration (aligning multiple point clouds), segmentation (isolating specific features), and intricate analysis of spatial properties.

![A screenshot of a computer Description automatically generated](assets/ch02_figure_16_1730139261424713.png)

###### Figure 2-11\. CloudCompare GUI with a LiDAR Point Cloud in it.

This makes CloudCompare invaluable for researchers in fields like geology, surveying, and robotics, where precise manipulation and understanding of 3D point cloud data is crucial.

However, CloudCompare’s extensive feature set can present a steeper learning curve compared to more user-friendly reconstruction software. While there are tutorials and a supportive community, navigating its functionalities might require some experience with 3D data processing concepts.

### QGIS (Geospatial Solution)

Now, the second software is a bit more geospatial-oriented, and it’s called QGIS. To get your hands on QGIS, head over to [*https://qgis.org*](https://qgis.org). Again, that’s an open-source initiative, and you can download the one that is best suited to your OS. After installing everything, you have the ability to import your data, including 3D Point Clouds. What is interesting is you have the spatial context. Whenever your Point Cloud is to your reference, then you will see that it’s nicely aligned with an Open Street Map layer.

![](assets/ch02_figure_17_1730139261424733.png)

###### Figure 2-12\. QGIS GUI with the point cloud and layers overlayed

As you can see, it creates a nice overlay between the layer: QGIS is my go-to recommendation whenever you are dealing with a geospatial application where you need to make some queries or handle different types of modalities like Spatial Raster imagery, Vector datasets, and Point Cloud / CityGML models.

### Blender (Geometric Modelling & Rendering)

After Potree, let me introduce Blender. Blender is very well known in the Computer Graphics community, especially for geometric modeling and rendering. More than that, Blender extends the possibility of working with meshes and 3D models on various tasks: rendering, rigging, VFX, Sculpting, Simulations, Animation, Modelling, Motion Tracking, and more. You will actually see the use of Blender for creating animated films, 3D applications, visual effects, and more.

![A wall with orange and black paint Description automatically generated with medium confidence](assets/ch02_figure_18_1730139261424749.png)

###### Figure 2-13\. A 3D Point Cloud inside Blender

Suppose we tie Blender to 3D Data Science. In that case, we can use scripting to tie any of our workflows to Blender’s abilities to improve data visualization and modeling stages.

### MeshLab (Geometric Modeling)

After Blender, we can move on to another fantastic piece of software called MeshLab.

![A house with a porch and a table Description automatically generated with medium confidence](assets/ch02_figure_19_1730139261424766.png)

###### Figure 2-14\. The same 3D Point Cloud inside MeshLab

This again is an open-source initiative that you can get from the web: [*https://www.meshlab.net/*](https://www.meshlab.net/). This software is mainly geared at processing and editing 3D triangular mesh modalities, but you can actually use it for Point Clouds as well. While the GUI may look a bit outdated, it hosts some of the most advanced features like aligning datasets, color processing, 3D reconstruction, 3D change detection, model conversion, simplification, refinement, and more. Meshlab stands as the open-source reference for 3D mesh processing, and CloudCompare stands for 3D Point Cloud Processing. Therefore, having it as part of your starter pack is a major benefit to quickly prototype solutions.

### MagicaVoxel (Voxel Editing)

MagicaVoxel is an open-source software that is geared at visualizing, editing, and creating wonderful renderings using 3D voxels. You can get a release from the main website ([*https://ephtracy.github.io/*](https://ephtracy.github.io/)), which is suited to your OS. Once downloaded, you can directly execute it and start visualizing and editing your 3D data. A nice feature allows you to import meshes directly, which are then displayed as voxel assembly on the fly. It is also a very intuitive way to understand a data structure or the relationships between the constituents of your scene.

![](assets/ch02_figure_20_1730139261424782.png)

###### Figure 2-15\. A voxel assembly of a castle

If you would like to visualize only your datasets, there is a standalone called [MagicaVoxel Viewer](https://ephtracy.github.io/index.xhtml?page=mv_renderer). With it, you can add your mesh files (.obj) or depth maps to a folder and visualize them as voxel assemblies on the fly.

Thus, MagicaVoxel is a useful additional tool that will allow you to have outbounds from your 3D Data Science Projects.

### FreeCAD (CAD)

When it comes to Computer-Aided-Design (CAD), the largest reference that you may be aware of is AutoCAD (Autodesk). Unfortunately, it does not fall under the Open-Source initiative; therefore, here is an alternative: FreeCAD. FreeCAD is an open-source 3D modeler made to design real-life 3D objects of any size. It is also largely based on the parametric-modeling approach, which permits the editing of the size of various components and seeing the changes in the relations of these. Also, FreeCAD has some interesting Finite Element Analysis (FEA) tools and dedicated Building Information Modelling (BIM) tools. As such, FreeCAD is very useful if you want to explore 3D datasets related to engineering applications.

![](assets/ch02_figure_21_1730139261424802.png)

While these are very convenient, to grasp the full might of 3D data science, it is paramount to leverage Python. To ensure a solid grounding, let me share the minimalist Python Setup and libraries for 3D Data Science.

## 3D Visualization Software

3D data visualization software are designed to create visual representations of 3D data. By transforming complex data sets into interactive and understandable experiences, they largely aid in the analysis, interpretation, and communication of 3D information. Especially, they enable interactive exploration for users to interact with immersive scenes.

### Unity (Game Engine)

Unity ([*https://unity.com/*](https://unity.com/)) helps you transform complex 3D data into interactive, immersive experiences that captivate and inform. As a platform renowned for its game development capabilities, Unity also excels in the realm of 3D data visualization. One of Unity’s standout features is its real-time rendering engine. This allows you to visualize 3D data with stunning visuals and smooth animations, bringing your datasets to life in a way that’s both engaging and informative.

![](assets/ch02_figure_22_1730139261424821.png)

Unity’s interactive capabilities enable users to explore data from all angles, manipulate objects, and interact with simulations in real time. This fosters a more immersive and engaging experience, enabling users to acquire deeper insights from their data. Another advantage of Unity is its cross-platform compatibility. Whether you’re targeting desktop computers, mobile devices, or virtual reality headsets, Unity allows you to create experiences that run seamlessly across various platforms.

To streamline the development process, Unity offers a vast asset store filled with pre-built assets and tools. This means you can quickly find and incorporate elements like models, textures, and scripts into your visualizations, saving you time and effort.

### Unreal Engine (Game Engine)

While Unity has established itself as a powerhouse for 3D data visualization, another formidable contender emerges: Unreal Engine ([*https://www.unrealengine.com/*](https://www.unrealengine.com/)). As someone who has explored both platforms, I’m here to delve into Unreal Engine’s strengths and how it can empower you to create impactful visualizations.

One of Unreal Engine’s most striking features is its unmatched visual fidelity. Its real-time rendering engine, meticulously crafted for the gaming industry, pushes the boundaries of graphical detail. Imagine showcasing your complex 3D data sets with breathtaking lighting effects, photorealistic textures, and stunning particle systems. This level of visual polish can truly captivate your audience and immerse them in the data itself.

![](assets/ch02_figure_23_1730139261424839.png)

Similar to Unity, Unreal Engine boasts impressive interactive capabilities. Users can explore data from all angles, manipulate objects in real time, and even trigger simulations. This interactivity fosters deeper engagement and allows for a more intuitive understanding of the information being presented. Whether you’re visualizing a scientific model, an architectural design, or an engineering project, Unreal Engine empowers your viewers to delve deeper and glean valuable insights.

No matter your choice, both Unity and Unreal Engine empower you to unlock the potential of creating 3D data immersive experience, among which Virtual Reality and Augmented Reality.

### Potree (Point Cloud Web Visualization)

My third recommendation is a solution for sharing your projects on the web. This “software” is called Potree ([*https://github.com/potree/potree*](https://github.com/potree/potree)). It was mainly developed by Marcus Shutz based on the work at TU Wien called Scanopy.

![](assets/ch02_figure_24_1730139261424856.png)

###### Figure 2-16\. Potree Desktop Point Cloud Visualization

With Potree, you can basically push your 3D Point Cloud onto the web by leveraging a data structure—a modified Nested Octree—that will handle massive datasets and allow you to interact with your point cloud in real time. To get started, you could try out the Desktop version, which was built with Electron. To get your hands on it, just go to this GitHub Repository (https://github.com/potree/PotreeDesktop) and download the latest release.

From there, you can unzip the archive, launch the Portree, and drag and drop a 3D point cloud in the .las file format within the GUI. That will trigger an indexing process (E.g., Potree 2.0 version), which, upon completion, results in your point cloud being usable through an out-of-core mechanism in real time. You can use Potree to share your creations with other people very easily and give them access to tools like measurements, taking some surfaces, extracting information, and more. It is great to offer the possibility to visualize and interact slightly with the Point Cloud in full 3D on the web without having them depending on a specific hardware configuration.

### ParaView (3D Data Visualization and Analysis)

I have found ParaView to be an invaluable tool in my arsenal. It’s not a flashy game engine, but it excels in what it does best: providing a powerful and versatile platform for scientific data visualization and analysis.

ParaView’s strength lies in its ability to handle a wide range of data formats, from point clouds and meshes to complex volumetric data. Whether you’re working with intricate simulations, medical scans, or geological surveys, ParaView can ingest it all.

![](assets/ch02_figure_25_1730139261424875.png)

Upon loading your data, a wide range of visualization tools becomes available to you. From basic rendering techniques to advanced filtering and volume rendering, ParaView empowers you to create clear, informative, and even aesthetically pleasing visualizations of your data.

What truly sets ParaView apart is its focus on interactivity. I can explore my data from all angles, slice and dice it in real-time, and apply different visualization techniques on the fly. This enables me to acquire a more profound comprehension of the fundamental linkages and patterns within the data.

###### Note

Additionally, ParaView integrates seamlessly with Python, which can alloww to automate tasks and create custom workflows that perfectly suit specific needs.

Here’s where ParaView truly shines for me:

Scientific Data Exploration

Dive into complex scientific data sets like climate models, fluid simulations, or protein structures, uncovering hidden trends and patterns through interactive visualization.

Engineering Analysis

Visualize the results of engineering simulations, such as stress distribution in a bridge or airflow around a vehicle, gaining valuable insights for design optimization.

Medical Data Visualization

Examine medical scans such as MRI or CT pictures, altering and viewing them meticulously to assist in diagnosis and therapy planning.

While ParaView might not be as flashy as some other 3D visualization software, its power lies in its efficiency and versatility. If you’re looking for a robust and user-friendly platform for scientific data visualization and analysis, ParaView is definitely worth exploring.

# Summary

In this chapter, we have laid the groundwork for your 3D data science journey by introducing the essential components of a successful project: the resources to fall back on, a sound hardware setup, and the local software solutions. Think of it as your 3D data science starter pack.

As a summary to guide you, here are its key components:

Knowledge and Resources

A solid foundation in mathematics, computer science, and 3D data makes things easy to grasp. We have explored areas like linear algebra, geometry, and AI, which are super useful as we delve into deeper layers.

Hardware Setup

The hardware recommendations for setting up your local 3D development environment and the possibilities if you choose Cloud Computing.

Software and Tools

The right tools can make all the difference. We’ve touched on essential software categories and their applications in 3D data science.

With these building blocks in place, you are well-prepared to tackle the most complex projects, but naturally, what is the next stage?

*   Setting-up a tailored programming environment with Python and its rich ecosystem of libraries.

*   Understanding how to source, create, and manage 3D data.

# About the Author

**Florent Poux** is an esteemed authority in the field of 3D data science. He teaches and conducts research for top EU Universities. He is also the Head Professor of the 3D Geodata Academy and Innovation Director for FrenchTech120 Companies. With a decade of experience, Florent’s expertise in Python and its applications to 3D data is unrivaled. His groundbreaking research and real-world contributions have garnered acclaim in academia and industries with several awards. His unique journey merges a deep academic perspective with a pragmatic view of creating innovative 3D products and solutions. Whether you’re a coder, data scientist, engineer, or curious researcher, Florent’s insights will propel you toward new frontiers and exciting opportunities in this rapidly evolving field.