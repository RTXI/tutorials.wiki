[[Back|Home]]

###<a name="top"></a>Posting Bugs and Issues

RTXI is in active development, and our work depends heavily on user feedback. This tutorial provides instructions for creating bug reports, posting questions about issues, making feature requests, etc. through GitHub. Though email will also work, we strongly encourage using GitHub so that users can see existing issues and contribute to overall discussion. To use GitHub, you will need a [[GitHub account|https://github.com/join]]. 

**Note:** For the sake of absolute clarity, please do not actually create an issue in the process of going though this tutorial. Any comments on this tutorial should be directed to the issues section of our [[tutorials repository|https://github.com/rtxi/tutorials/issues]]

###Table of Contents
1. [Navigate to a Repository](#1)
2. [Go to the Issues Page](#2)
3. [Create a Post](#3)
  1. [Feature Requests](#3.1)
  2. [Questions](#3.2)
  3. [Bug Reports](#3.3)
4. [Configure Email Notifications](#4)

###<a name="1"></a>Navigate to a Repository
Back to [top](#top)  

Suppose you have a bug to report on our IIR filter module. To post the bug, the first step is to find the module's repository. Go to our repository list at https://github.com/rtxi. 

In the search box, type "IIR-filter". This will pull up the IIR-filter repository. Click on it to enter. 

**Note:** GitHub's search box isn't very permissive of alternate spellings or punctuation. If a repository cannot be found quickly through the search box, you can navigate using the widget at the bottom of the page. If you think that a repository is unintuitively named, please post an issue. 

###<a name="2"></a>Go to the Issues Page
Back to [top](#top)  

When you first open a repository, you'll see a screen that looks like this:

This page shows the files in the repository and displays the README.md file. To navigate to the issues section, click on the "Issues" tab on the sidebar.

###<a name="3"></a>Create a Post
Back to [top](#top)  

You will see a page similar to this: 

On this page, you can see currently open issues and those that have been resolved in the past. To create a new issue, click on the green "New Issue" button. If you are not already signed in to GitHub, you will be prompted to do so now. 

This will open the issue-creation page. On the sidebar, you'll notice several labels can be applied to a post. Select any that are relevant to your issue. To help us understand posted issues with as little confusion or misunderstandings as possible, we request specific information for some types of posts. 

**Note:** All posts are formatted using Markdown. For questions regarding syntax, [[this website|http://daringfireball.net/projects/markdown/basics]] may help. 

####<a name="3.1"></a>Feature Requests
Back to [top](#top) 
 
A feature request is some functionality that you'd to see added for a specific module or repository. To give us a clear understanding of what you want and why you need it, please describe:  
1. Your version of RTXI  
2. What you're using the module for  
3. What you need the module to do  

####<a name="3.2"></a>Questions
Back to [top](#top)  

For general questions regarding installation, specific modules, etc. first consult our [[tutorials|https://github.com/rtxi/tutorials/wiki]] and README.md files displayed in each repository. If you cannot find the answers to your questions, feel free to post them. We'll respond as soon as we can. 

####<a name="3.3"></a>Bug Reports
Back to [top](#top)  

For bug reports, we will need as much information regarding the nature of the errors as possible. The first thing we need is an accurate description of what the bug is, what it does, and how it's triggered. To help us in those regards, re-trigger the bug in GDB, the GNU Debugger. If it is not already installed, simply run `sudo apt-get install gdb`.

**Warning:** GDB will not allow RTXI to run in real-time and should only be used for debugging purposes.  

To run RTXI in GDB, go to the command line. Instead of opening RTXI as usual, run:
````
sudo gdb rtxi
````

This will load RTXI within the debugger. To run it, simply enter:
````
run
````

Once RTXI is running, recreate your issue. If the bug doesn't cause RTXI to crash, exit out of the program, but either way, run a backtrace within the debugger. Enter:
````
bt
````

This will give a backtrace that summarizes what was happening during the bug-related issue.

To submit a bug report here, give us:  
1. What the bug does  
2. What triggers the bug  
3. The backtrace output  

###<a name="4"></a>Configure Email Notifications
Back to [top](#top)  
  
By default, GitHub will send you emails regarding updates and replies to your posts. It will also send email updates regarding posts to any repositories you are 'watching.' These settings can be configured through the [[Notification Settings|https://github.com/settings/notifications]] page on your account. 