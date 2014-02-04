###TO DO:

* Install Git
* Create a Repository
* Basic Git Workflow
* Making RTXI Modules

###Introduction <a name="top"></a>

This tutorial is intended to show how to use Git to clone RTXI repositories and to contribute to module development. 

Git is a revision control tool, meaning that it is a method to track changes in a set of files over time. In many applications, such as Word, saving a file overwrites existing data. Git does the opposite. It enables users to store all revisions and revert between them as needed. For large projects, this is extremely helpful. 

Git also functions as a collaborative tool, enabling users to make local copies of a common project and modify them as needed. Users track their own changes and those of others, and Git incorporates tools that enable branching and merging of projects. 

RTXI code is stored on [GitHub](https://www.github.com), the largest hosting service for Git repositories. The decision was based on ease of use for the developers and its ability for end users to aid in development by supplying their own RTXI modules for everyone to use. The following instruction details the process of installing Git, obtaining source code from our GitHub repository, and submitting new modules back to GitHub. Needed commands will be explained as they come up, so this tutorial also serves as an abbreviated introduction to Git syntax. For dedicated Git tutorials, there are many available on the Web. These are a couple:
  * An [interactive tutorial](http://try.github.io/levels/1/challenges/1) for Git syntax. 
  * Or you can just go to the [Git documentation](http://git-scm.com/documentation) directly. 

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
  sudo apt-get install git-core 
````  

Enter your password, and git will be installed. If you are using another distribution, like Scientific Linux, you may have a different package manager, such as yum. Check online for the appropriate syntax. 

Once git is installed, configure it with your username and/or email address. This is often preferred in development scenarios to identify what modifications were made by which user. GitHub also maps Git user email addresses to GitHub accounts. Note that you **DO NOT** have to give your real name. Any name will do, as all that is needed is a way to identify who has done what. Technically, Git does not check email address validity, either, but for collaborate work, it is best to provide some address so that people can ask each other questions. If concerned about privacy, GitHub provides [assistance](https://help.github.com/articles/keeping-your-email-address-private) to help users protect their email addresses. 

To set up the user names, run:
````
  git config --global user.name "Your name goes here"
  git config --global user.email your@address.here
````  

The `git` part of each command specifies that the script that follows contains Git commands. Git provides a library of functions for executing version control. Rather than have them directly incorporated into system libraries, they are made accessible by preceding the command with `git`. Therefore, these commands and all other git commands we will use start with `git`. 

The second part, `config`, is used to configure information, which is stored in a hidden file. The tag `--global` means that the changes to the user configuration are to affect all user repositories. The details are saved in a hidden file called .gitconfig stored at the base of the user's home directory (`~/.gitconfig`). Other options allow for different scopes of the effects of configuration changes. `--local` is the default behavior and specifies that changes be written to hidden file in the working directory called `.git/config`. You can see what has been set in the config files by running `git config --list`. 

>Quick Note: Should you ever need help with a Git command, you can use `git help <commandname>` to check the Git documentation in the Terminal. For example, if unsure about `config`, run `git help config`. Do not enter brackets.  

Now, set up an editor for Git to use by default. Editors are used for users to enter comments and messages to explain the changes they make. For our purposes, we will use the default editor, nano. 
````
  git config --global core.editor nano
````  

Next, set up a default diff tool. When users make changes to files, they can use Git to save a permanent snapshot of them, a process called a "commit". Rather than save every file with each commit, Git only tracks the changes that have taken place. To find those changes, Git uses a diff tool, a tool that compares files and outputs their differences. The tool we will use is vimdiff, but many others are available. We will also use vimdiff as the default merge tool, meaning that vimdiff will be used to merge different versions of the same file into one. 
````
  git config --global diff.tool vimdiff
  git config --global merge.tool vimdiff
````  

Git may use vimdiff by default, but setting it as done above precludes the need to check default behaviors. 

###Create a GitHub Account
Back to [top](#top)

This section details how to create a GitHub account. The rationale for using GitHub accounts is to improve the ease by which users can write, document, and contribute modules for RTXI. GitHub provides many tools to make the process very simple, and accounts are free as long as they are public.  

Go to the [GitHub site](https://github.com) and create an account. On the base url, you will be directed to your information to create a user account. Create a username and provide an email address, and you will have created a GitHub account. 

Peruse the introductory material on the site if you wish, and then proceed to link Git installed on your computer with GitHub. GitHub's servers are stored in an off-site location, and they require an Internet connection to view and alter stored data. Git enables users to track remote repositories, which are repositories stored in a location not accessible in person. To ensure that repositories are being altered by their owners, GitHub uses SH


###Clone from the RTXI GitHub Repository <a name="clonerepos"></a>
Back to [top](#top)

Create a new directory to contain files to be cloned from RTXI. This tutorial will call it "plugins." 
````
  mkdir plugins
````  

Now, use `git init` to make a bare Git repository. 
````
  git init
````  

This command specifies that the directory is to be treated as a Git repository. By default, Git does not track *any* files. User must enable it in a directory of their choosing. Once executed, this function creates a hidden directory called ".git/" that stores information regarding the repository contained in the directory. 

>Quick Note: Git exists as a version control system. It is not advisable to use it for backing up general-use files, such as videos and object files. The entire process gets encumbered quickly. 

Now, clone the repository. Developers for new modules are expected to base it on DefaultGUIModel, so we will clone MyPluginGUI, a module derived from DefaultGUIModel with a simplified interface. Type:
````
  git clone https://github.com/RTXI/plugin-template plugin_template
````  

The `clone` command copies the files in a repository to the directory in which the command was executed. In this case, the repository is stored in the GitHub servers, so it must be accessed remotely. This is done by specifying the URL for the repository. Different transfer protocols can be used. The one in this example uses HTTPS. Should you be interested, a [list of supported transfer protocols](http://git-scm.com/book/en/Git-on-the-Server-The-Protocols) is available in the Git documentation. Further explanation is beyond the scope of this tutorial. 

The last parameter, `plugin_template`, sets the name of the directory in which all the cloned information will be stored. This parameter is option. If left blank, the directory name defaults to the name of the repository being cloned. 

Now that clone is executed, look at the directory contents and you will see a subdirectory called plugin_template. Inside there are the source files for MyPluginGUI. An explanation of the header and source files is viewable [here](https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code). 
