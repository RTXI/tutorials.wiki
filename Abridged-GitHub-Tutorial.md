###Introduction <a name="top"></a>

This tutorial is intended to show how to use Git to clone RTXI repositories and to contribute to module development. 

Git is a revision control tool, meaning that it is a method to track changes in a set of files over time. In many applications, such as Word, saving a file overwrites existing data. Git does the opposite. It enables users to store all revisions and revert between them as needed. For large projects, this is extremely helpful. 

Git also functions as a collaborative tool, enabling users to make local copies of a common project and modify them as needed. Users track their own changes and those of others, and Git incorporates tools that enable branching and merging of projects. 

RTXI code is stored on [GitHub](https://www.github.com), the largest hosting service for Git repositories. The decision was based on ease of use for the developers and its ability for end users to aid in development by supplying their own RTXI modules for everyone to use. The following instruction detail the process of installing Git, obtaining source code from our GitHub repository, and submitting new modules back to GitHub. Needed commands will be explained as they come up, so this tutorial also serves as an introduction to Git syntax. For dedicated Git tutorials, many good tutorials are available on the Web. These are a couple:
  * An [interactive tutorial](http://try.github.io/levels/1/challenges/1) for Git syntax. 
  * Or you can just go to the [Git documentation](http://git-scm.com/documentation) directly. 

<br></br>
**NOTE** This tutorial is for Linux and uses the command line. GitHub provides its own application for Windows and MacOS, but users are encouraged to use Linux instead. Should you elect to use Windows or MacOS, [here](https://help.github.com/articles/set-up-git) is a good place to start. Further advice is not within the scope of this tutorial. 

###Steps 
1. [Install Git](#installgit)
2. [Clone from the RTXI GitHub Repository](#clonerepos)
3. [Fork off of DefaultGUIModel](#forkoff)
4. [Build New Modules](#gitoverview)
5. [Submit a Pull Request](#submitpull)
6. [Incorporate the Plugin into the RTXI Repository](#wecheckit)

###Install Git <a name="installgit"></a>
Back to [top](#top)

Naturally, to use Git, one must install it. Open the terminal and enter:
````
  sudo apt-get install git 
````
Enter your password, and git will be installed. If you are using another distribution, like Scientific Linux, you may have a different package manager, such as yum. Check online for the appropriate syntax. 

###Clone from the RTXI GitHub Repository
Back to [top](#top)

