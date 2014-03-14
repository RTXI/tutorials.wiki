###Introduction  

This tutorial is intended to demonstrate how to patch a Linux kernel so that it can run in real time. This tutorial is written with RTXI v2.0 in mind, so we will use Xenomai when patching the kernel. Feel free to use some other real-time software, such as RTAI, but keep in mind that RTXI development is focused solely on Xenomai from v2.0 and onwards.  

The instructions below are make under the assumption that you are booted into Scientific Linux 6.5. The scripts will also work for Ubuntu, but given the trajectory of future development for RTXI, Scientific Linux is preferable.  

As a whole, this process is very simple.  

###Table of Contents <a name="top"></a>
1. [Clone the Current Version of RTXI](#clone)
2. [Install Dependencies](#depend)
3. [Patch the Kernel](#patch)

####Clone the current version of RTXI <a name="clone"></a>
Back to [top](#top)

The first step is to clone RTXI sources from our GitHub repository. This can be done in your home directory of another of your choosing. If you do know how to so that or what that means, please look through our quick tutorials on using the [command line](https://github.com/RTXI/tutorials/wiki/How-to-Use-the-Terminal) and [Git](https://github.com/RTXI/tutorials/wiki/Basic-Git-Workflow). 

Now, clone the repository at `https://github.com/RTXI/rtxi.git`. 

If you already have an RTXI repository, you can use `git pull` or the combination of `git fetch` and `git merge`. If the merging utility cannot take care of everything, you'll need to handle the files manually. 
