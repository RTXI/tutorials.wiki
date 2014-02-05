###Introduction

The following outlines the development process for building RTXI modules. It is assumed that the user has Git installed, a GitHub account, and a basic knowledge of Git syntax. Should that not be the case, this site provides tutorials, and there are many available on the web. 

###Fork from RTXI
####Log into GitHub

####Go the the RTXI Plugin-Template Repository 

####Fork the RTXI Repository

###Clone onto a Local Machine 

Now, clone the repository. Developers for new modules are expected to base it on DefaultGUIModel, so we will clone MyPluginGUI, a module derived from DefaultGUIModel with a simplified interface. Type:
````
  git clone https://github.com/RTXI/plugin-template plugin_template
````  

The `clone` command copies the files in a repository to the directory in which the command was executed. In this case, the repository is stored in the GitHub servers, so it must be accessed remotely. This is done by specifying the URL for the repository. Different transfer protocols can be used. The one in this example uses HTTPS. Should you be interested, a [list of supported transfer protocols](http://git-scm.com/book/en/Git-on-the-Server-The-Protocols) is available in the Git documentation. Further explanation is beyond the scope of this tutorial. 

The last parameter, `plugin_template`, sets the name of the directory in which all the cloned information will be stored. This parameter is option. If left blank, the directory name defaults to the name of the repository being cloned. 

Now that clone is executed, look at the directory contents and you will see a subdirectory called plugin_template. Inside there are the source files for MyPluginGUI. An explanation of the header and source files is viewable [here](https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code). 

###Modify Files

###Push to Your GitHub Repository

###Submit a Pull Request

###Summary