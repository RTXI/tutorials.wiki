[[Back|Git Tutorials]]
###Introduction <a name="top"></a>

This tutorial provides a basic introduction to Git syntax and the development process. For the first part of the tutorial, you need to have Git installed, and for the second, you will need a GitHub account. 

**NOTE** This tutorial is for Linux and uses the command line. GitHub provides its own application for Windows and MacOS, but users are encouraged to use Linux instead. Should you elect to use Windows or MacOS, [here](https://help.github.com/articles/set-up-git) is a good place to start. Further advice is not within the scope of this tutorial. 

###Table of Contents
1. [Introduction](#top)
2. [Using Local Repositories](#lrepos)
  1. [Initialization](#init)
  2. [Adding Files](#add)
  3. [Commit Files](#commit)
  4. [Undo a Commit](#undo)
  5. [Branch Repositories](#branch)
  6. [Commit Branches](#commitbranch)
  7. [Compare Branches](#compare)
  8. [Merge Branches](#merge)
3. [Using Remote Repositories](#rrepos)
  1. [Create Repository on GitHub](#create)
  2. [Clone a GitHub Repository](#clone)
  3. [Pull from a Remote](#pull)
  4. [Push to a Remote](#push)
4. [Summary](#summary)

###Using Local Repositories <a name="lrepos"></a>

####Initialization <a name="init"></a>
Back to [top](#top)  

Git enables users to track local changes and development paths. First, go the base of your home directory, '~', and create a new directory:
````
  mkdir plugins
  cd plugins
  mkdir practice
  cd practice
````
<center>![terminal][img1]</center>
<br></br>

Now, from within the plugins directory, run:
````
  git init
````  
<center>![terminal][img2]</center>
<br></br>


This command specifies that the directory is to be treated as a Git repository. By default, Git does not track *any* files. User must enable it in a directory of their choosing. Once executed, this function creates a hidden directory called ".git/" that stores information regarding the repository contained in the directory. 

>Quick Note: Git exists as a version control system. It is not advisable to use it for backing up general-use files, such as videos and object files. The entire process gets encumbered quickly. 

####Adding Files to the Staging Area <a name="add"></a>
Back to [top](#top)  

The directory is currently empty, so create some files:
````
  touch file1.txt
  touch file2.txt
  touch file3.txt
````
<center>![terminal][img3]</center>
<br></br>


These files have been added to the repository, or in Git terminology, the **working tree**. The working tree refers to all of the files that originate from the base of the directory, which in this case is `~/plugins`. 

By default, Git does not track files that are added to the directory. Users have to specify that they be tracked. This is done by the `add` command. Git does, though tell what files are and are not being tracked. Simply use `git status`
````
  git status
````
<center>![terminal][img4]</center>
<br></br>


````
  git add file1.txt file2.txt file2.txt
````
<center>![terminal][img5]</center>
<br></br>

`git add` adds the files to what is called the **staging area**. Basically, this command generates a snapshot of the files and stores them without adding them to the permanent version history. In other words, Git is aware of the files, but it has not added them to the permanent version history. Basically, git has a 2-stage revision process. The first is to send modified or new files to the staging area, and the second is to commit them to the permanent version history. This has its advantages in that it enables users to add files to a repository as a group that together functions properly. Reverting from one set of changes to another is simply a process of switching to another snapshot in the permanent history. This process is explained later. 

To show what files are in the stating area, use:
````
  git status
````
<center>![terminal][img6]</center>
<br></br>

If needed, it is possible to unstage files that were added with `git add`. Git gives the user the command 
`git rm --cached <filename>`. Try it on one of the files and see the changes made to the staging area. 
````
  git rm --cached file1.txt
  git status
````

The following assumes that all three files are added to the staging area. 

####Commit Files <a name="commit"></a>
Back to [top](#top)  

With the files added to the staging area, the next step is to add them to the permanent version history. In Git, this process is called a **commit**. Use the `commit` command. 
````
  git commit file1.txt file2.txt file3.txt -m "First commit"
````

<center>![terminal][img8]</center>
<br></br>

The `commit` command adds files in the staging area to the repository. Each commit requires a message that is intended to describe the changes that took place. This can be done in the command line by using `-m` followed by the message in quotation marks. If this is omitted, Git defaults to a text editor where users can type the message. The `commit` command is completed when the user saves the message and exits the editor. 

Because all the files in the staging area were committed in the last command, there are all removed from the staging area. You can check with `git status`.

The version history is in essence a list of commits. To view the complete history of the project, use:
````
  git log
````
<center>![terminal][img9]</center>
<br></br>

This outputs a list of all the commits, when they were made, the author, the commit messages, and other information. The string at the top of seemingly random letters is an encrypted hash of the changes that were made. A hash is a string that encodes data and is produced by a hash function. Ideally, a hash function is implemented such that a small change in the data it encodes results in a large, unpredictable change in the hash. This enables users to check the file's integrity and makes it exceedingly difficult to alter the commit history. The latter is especially important. 


####(Optional) Undo a Commit <a name="undo"></a>
Back to [top](#top)  

If you ever commit something and wish to revert your changes, use the `reset` command. There are several options. The first is:
````
  git reset --hard HEAD~1
````
This command erases **everything** that was altered after the previous commit and sets the working tree to the previous commit. The `--hard` induces the erasure, and `HEAD~1` moves to the previous commit. `HEAD` is a pointer that Git uses to point to a specific commit in a branch. `HEAD` by default points to the latest commit, so to access previous ones, use `~X` where X is the number of commits ago you want to go. 

Be very careful when using `--hard`. 

The second option:
````
  git reset --mixed HEAD~1
````
-OR-
````
  git reset HEAD~1
````
This file preserves the changes made but reverts the HEAD pointer back one commit. The changes are unstaged, so the working directory matches the previous commit. 

The last option:
````
  git reset --soft HEAD~1
````

The only change is that the most recent commit is reversed. The staging area is the same; it reflects the changes that have been made between the commit to be erased and its predecessor. This option exactly reverses the effects of a `git commit` command. 

The following assumes that the commit has not been reversed. All three files are committed in the repository. 

####Branch Repositories <a name="branch"></a>
Back to [top](#top)  

Now that a commit has been made, branch off and create a new working tree. Currently, HEAD points to the last commit of the original branch, called "master". This is the default name. It is generally best practice to branch off of master to make changes and then merge changes back to master once they have been thoroughly audited. 

Create a branch called "testing":
````
  git branch testing
````

This creates a new branch called "testing". By default, it copies the state pointed to by HEAD, but it is possible to branch off of previous commits. To list the available branches, use `git branch`. To switch to the newly created branch, use:
````
git checkout testing
````
<center>![terminal][img10]</center>
<br></br>

Now, HEAD is pointing to "testing" instead of "master". Any commits made will be applied to "testing" and not "master" as long as "testing" is checked out. The converse is true should "master" be checked out instead. 

####Commit Branches <a name="commitbranch"></a>
Back to [top](#top)  

Change the current files. This command will add text to the files saying, "This is <filename>". You can use `more <filename>` or `cat <filename>` to output the contents of a file into the terminal. 
````
  ls -1 | xargs -I {} bash -c "echo 'This is '{} > {}"
````
<center>![terminal][img11]</center>
<br></br>

Now that the files have been altered, run `git status` to see what Git has noticed. Stage the changes and commit them:
````
  git add .
  git commit . -m "First Branch Commit"
````
<center>![terminal][img13]</center>
<br></br>

<center>![terminal][img14]</center>
<br></br>

The `.` operator causes commands to affect all files in a directory. Using it is easier than typing individual file names. 

####Compare Branches <a name="compare"></a>
Back to [top](#top)  

Now that "master" and "testing" differ with one another, switch between them to see the differences.
````
  git checkout master
  ls | xargs more
  git checkout testing
  ls | xargs more
````
Individually looking through files in different branches can be cumbersome. To output the differences directly, use the `diff` command. 
````
  git diff master testing
````
<center>![terminal][img15]</center>
<br></br>

The output should look like:

####Merge Branches <a name="merge"></a>
Back to [top](#top)  

As the changes in "testing" are fully functional, merge them back to "master". Check out the "master" branch and use the `merge` command.
````
  git checkout master
  git merge testing
````
<center>![terminal][img16]</center>
<br></br>

You will see an output that summarizes the changes. The `merge` command creates a new commit that follows the previous version of "master". 

If the merge is successful, there is no need for the "testing" branch. Delete it.
````
  git branch -d testing
````
<center>![terminal][img17]</center>
<br></br>

###Using Remote Repositories <a name="rrepos"></a>
Back to [top](#top)  

Remote repositories refer to storage locations outside a user's local repository. The remote in this example is GitHub, so it is necessary to have a GitHub account. Also, GitHub has no command line interface, so it is not possible to create repositories on a local machine and then sync them to GitHub. The process must be done in reverse. 

####Create a Repository on GitHub  <a name="create"></a>
Back to [top](#top)  

To begin, log into GitHub and create a new repository. Call it remote-test. 

<center>![terminal][img18]</center>  
A new remote repository can be created from the home page of your account. 
<br></br>

<br></br>
<center>![terminal][img19]</center>
<br></br>


####Clone a GitHub Repository  <a name="clone"></a>
Back to [top](#top)  

Now that the repository is available online, create a copy in your local directory. Go to `~/plugins`, and enter:
````
  git clone https://github.com/<username>/remote-test.git
````
<center>![terminal][img20]</center>
<br></br>

Be sure to enter your username in place of <username> in the URL. You will be prompted to provide your GitHub username and password, and once that is done, the repository will be created on your local machine. 

In addition to the files copied from GitHub, Git stores the address of the remote repository. By default, the name is "origin". See details on remote repositories with `git remote -v`. 

#####Push to a Remote <a name="push"></a>
Back to [top](#top)  

Make some changes to the directory. Add some files, edit them, etc. Then, stage and commit them. 
````
  touch file1 file2 file3
  git add .
  git commit . "Local commit to push to remote repository"
````
<center>![terminal][img21]</center>
<br></br>

Now, send these changes to the remote. The command Git uses for this is `push`. 
````
  git push https://<username>@github.com/<username>/remote-test.git master
````
<center>![terminal][img22]</center>
<br></br>

Git pushes the changes to the master branch of the remote repository referenced by the URL.

One can similarly clone branches of a repository from GitHub and push back to them. It is possible to create branches inside GitHub. Alternately, one can create them on a local machine and push them back to GitHub. To create a new branch locally and store it in a new branch on GitHub, use:
````
  git push -u origin newbranch
````
Notice the `-u` option. It sets up tracking for the branch so that it can be pulled and pushed from remote repositories. 

####Pull from a Remote <a name="pull"></a>
Back to [top](#top)  

Just as one can push changes from a local machine to a remote, it is possible to 'pull' changes back from the remote to the local machine. This comes into play when modifying the same project on several machines or by several people. To pull the code and automatically merge the differences, use:
````
  git pull origin
````

If you want to observe the changes but not merge them, use:
````
  git fetch origin
````
This command fetches the changes from the remote repository for the user to compare with files on the local machine. Once they are determined to be safe for merging, enter the following from within the directory to which changes are to be merged:
````
  git merge <fetchedremote>
````

###Summary <a name="summary"></a>
Back to [top](#top)  

The above tutorial is a very basic introduction to Git. Git has many functions, and many of them overlap in their functionality. As such, there are often many ways to implement what was described above. 

Should you need more detail, the [Git documentation](http://git-scm.com/documentation) is an excellent place to start. Additional help can be found throughout the web:
* An [interactive tutorial](http://try.github.io/levels/1/challenges/1) for Git syntax. 
* A [user-made tutorial](http://www.vogella.com/tutorials/Git/article.html)
* A detailed site by Atlassian with [tutorials on Git and workflow](https://www.atlassian.com/git/)

[img1]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image1.png
[img2]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image2.png
[img3]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image3.png
[img4]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image4.png
[img5]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image5.png
[img6]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image6.png
[img7]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image7.png
[img8]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image8.png
[img9]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image9.png
[img10]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image10.png
[img11]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image11.png
[img12]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image12.png
[img13]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image13.png
[img14]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image14.png
[img15]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image15.png
[img16]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image16.png
[img17]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image17.png
[img18]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image18_v3.png
[img19]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image19_v2.png
[img20]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image20.png
[img21]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image21.png
[img22]: https://raw2.github.com/RTXI/tutorials/master/images/basic_git_workflow/image22.png