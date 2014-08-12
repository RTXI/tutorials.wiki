[[Back|Home]]

####Introduction  
Updates to RTXI and its modules are regularly pushed to the repository here on GitHub. Updates are handed on per-repository basis, meaning that updates to RTXI and its core plugins are held in the [RTXI repository](https://github.com/RTXI/rtxi) and updates to other modules in their own respective repositories. The process of performing updates is the broadly the same.

To update RTXI:

####1. Go to your RTXI directory.
````
$ cd ~/path/to/rtxi
````
####2. Pull in changes from GitHub.
Currently, RTXI 1.4 exists on the `master` branch of the RTXI repository and 2.0 on the `qt4` branch. In this example, we will pull changes to the 2.0 branch. Note that the branch you need corresponds to the version of RTXI you are running. 
````
$ git checkout qt4
$ git pull origin qt4
````
To pull changes from the master branch to your master branch, run:
````
$ git checkout master
$ git pull origin master
````
**Note:** You do not want to pull changes from one branch to a different one. If you do so accidentally, undo the changes by running `$ git reset --hard ORIG_HEAD`

####3. Recompile and Install RTXI.
````
$ cd scripts/
$ sudo bash install_rtxi.sh
````
When prompted, select the proper kernel configuration (1. Xenomai or 2. POSIX (non-RT) )  


That's it for updates to RTXI. For installing updates to modules, follow these instructions:

####1. Go to module directory.
````
$ cd /path/to/module 
````

####2. Pull changes from the remote. 
````
$ git pull origin master
````
In this example, it is assumed the updates are on the master branch. This may vary depending on how the module is maintained and who is maintaining it. All modules on the RTXI GitHub site have one branch called `master`.  

####3. Recompile and reinstall the module.
````
$ make
$ sudo make install
$ make clean #this command is optional
````
The module can then be opened within RTXI. Any previously saved workspaces that used the module will still function as long as the PARAMETERs, INPUTs, OUTPUTs, plugin name, etc. have not changed. 


That's it. Remember that with all of this, if an update breaks your module or RTXI installation, you can undo the changes by moving git to HEAD~1 (`$ git checkout HEAD~1`) and then reinstalling based on the steps outlined above. 

We encourage you to watch our RTXI repository so you get notifications regarding updates. 