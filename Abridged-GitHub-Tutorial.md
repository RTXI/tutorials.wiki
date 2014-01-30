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

Create a new directory to contain files to be cloned from RTXI. This tutorial will call it "plugins." 
````
  mkdir plugins
````
<br></br>
Now, use `git init` to make a bare Git repository. 
````
  git init
````
<br></br>
This command specifies that the directory is to be treated as a Git repository. By default, Git does not track *any* files. User must enable it in a directory of their choosing. Once executed, this function creates a hidden directory called ".git" that stores information regarding the repository contained in the directory. 

>Quick Note: Git exists as a version control system. It is not advisable to use it for backing up general-use files, like videos and executable code. `git` does compress files, but it is not intended to compress things like .flv and .mp3 files. The entire process gets encumbered quickly. 

Now, clone the repository. Developers for new modules are expected to base it on DefaultGUIModel, so we will clone MyPluginGUI, a module derived from DefaultGUIModel with a simplified interface. Type:
````
  git clone https://github.com/RTXI/plugin-template
````
The clone command copies the files in a repository to the directory in which the command was executed. In this case, the repository is stored in the GitHub servers, so it must be accessed remotely. This is done by specifying the URL for the repository. 

Now that clone is executed, look at the directory contents and you will see a subdirectory called plugin_template. Inside there are the source files for MyPluginGUI. An explanation of the header and source files is viewable [here](#enter the correct URL here). 
