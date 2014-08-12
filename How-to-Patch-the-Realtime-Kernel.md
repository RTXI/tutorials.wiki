[[Back|Home]]

####Introduction  

This tutorial is intended to demonstrate how to patch and install a Linux kernel so that it can run in real time. This tutorial is written with RTXI v2.0 in mind, so we will use Xenomai when patching the kernel. Feel free to use some other real-time software, such as RTAI, but keep in mind that RTXI development is focused solely on Xenomai from v2.0 and onwards. Also keep in mind that this is more of a tutorial regarding how to use our scripts to patch the kernel. It will not cover more advanced topics, such as how to generate the patch itself.  

These instructions are made for Ubuntu 14.04.1. 

**Note:** The commands used in this tutorial will generate a real-time, Xenomai-patched Linux 3.8.13 kernel. It will *not* install RTXI. 

####1. Clone the current version of RTXI

The first step is to clone RTXI sources from our GitHub repository. This can be done in your home directory of another of your choosing. If you do know how to so that or what that means, please look through our quick tutorials on using the [command line](https://github.com/RTXI/tutorials/wiki/How-to-Use-the-Terminal) and [Git](https://github.com/RTXI/tutorials/wiki/Basic-Git-Workflow). 
````
  $ git clone https://github.com/RTXI/rtxi.git
````
If you already have an RTXI repository, you can use `git pull` or the combination of `git fetch` and `git merge`. If the merging utility cannot take care of everything, you'll need to handle the files manually. 

####2. Checkout the Qt4 branch
There are several development branches for RTXI. The branch for RTXI 2.0, which is currently unreleased, contains the kernel-patching script and is called `qt4` in reference to the transition from Qt3 in RTXI 1.x to Qt4 in version 2.x. 
````
  $ cd rtxi
  $ git checkout branch qt4
````

####3. Install dependencies
Installing the real-time kernel requires packages not included in the default RTXI installation. The install dependencies script is contained in the 'scripts' folder of the Qt4 branch. 
````
  $ cd scripts
  $ sudo bash install_dependencies.sh
````
You will be prompted for your password, and then the script will run updates, upgrades, and install new packages. It will also download, compile, and install the HDF5 and Qwt6 libraries. If you receive a prompt for kexec-tools to handle reboots, simply hit `ENTER` (default for `No`).

####4. Install the real-time kernel
Once dependencies are installed, run the installation script. 
````
  $ sudo bash install_rt_kernel.sh
````
The process will spew a prodigious amount of console output. After a while, you will be prompted to set kernel parameters before installation. The terminal will output a screen like this:

![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-1.png)

You will need to set the processor type for your computer before the kernel can be installed. The machine used in the making of this tutorial uses a 64-bit operating system running on an Intel i5 processor. For now, simply navigate to the processor configuration screen by moving with the arrow keys and hitting `ENTER` when `Processor type and features  --->` is highlighted. 

![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-2.png)

In the new screen, move down to `Processor family ...` and hit `ENTER`.
![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-3.png)

Now, select the processor configuration that corresponds to your machine. In my case, I select `Generic-x86-64`. Hit `ENTER` to change the setting and exit the menu. 

![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-4.png)

Now that the settings have been changed, exit the menu and save your changes. Use the left/right arrow keys to move through the options on the bottom of the configuration menu and select `< Exit >` to exit the submenu.  
![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-5.png)

Hit `< Exit >` again to exit the top menu.  
![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-6.png)

You will be prompted to save your changes. Select `< Yes >`.
![Config - 1](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/menuconfig-7.png)

Now all that remains is a matter of waiting. The installation process will take a while and will require your password for sudoer privileges, but when it's done, you will have a new kernel installed. To use it, reboot your machine. In the GRUB bootloader, you will see a new option that uses a kernel called '3.8.13-xenomai-2.6.3'. This is your new kernel. Select it to boot into your system. Sometimes, GRUB is configured to skip showing the menu. In that case, hold `SHIFT` while booting to display it.

**Note:** If your distribution uses a kernel newer than 3.8.13, it may hide the patched kernel in a submenu for older kernels. This is known to happen in Ubuntu, but behavior may differ in different Linux distributions. 

> Tip: To avoid having to specify which kernel to boot into at startup, edit the grub default settings, often found in /etc/default/grub and then run `sudo update-grub`.
