[[Back|Home]]

####Introduction  

This tutorial is intended to demonstrate how to patch and install a real-time Linux kernel. This tutorial is written for RTXI v2.0 and will use Xenomai to patch the kernel. Feel free to use some other real-time software, such as RTAI, but keep in mind that RTXI development is focused solely on Xenomai from v2.0 and onwards. Also keep in mind that this is more of a tutorial regarding how to use our scripts to patch the kernel. It will not cover more advanced topics, such as how to generate the patch itself.  

We encourage all users to manually patch their kernels because the compilation process produces a kernel specific to your hardware and its idiosyncrasies. Alternatively, one could use the liveCD to install the real-time kernel, along with the base operating system and RTXI, but keep in mind that performance could be slightly less and that there is a small chance for hardware-kernel incompatibilities. Also, remember that real-time depends on utilizing a system's resources as effectively as possible.  

**Note:** The commands used in this tutorial will generate a real-time, Xenomai-patched Linux 3.8.13 kernel. It will *not* install RTXI. 

####0. Check you CPU information
Kernel configuration will depend of the processor you currently have. If you do not know this already, you can check by running:
````
$ cat /proc/cpuinfo | grep "model name"
````

The output will display the information for every available core. 

####1. Clone the current version of RTXI

The first step is to clone RTXI sources from our GitHub repository. If you do know how to do that or what that means, look through our quick tutorials on using the [command line](https://github.com/RTXI/tutorials/wiki/How-to-Use-the-Terminal) and [Git](https://github.com/RTXI/tutorials/wiki/Basic-Git-Workflow). 
````
  $ git clone https://github.com/RTXI/rtxi.git
````
If you already have an RTXI repository, you can use `git pull` or the combination of `git fetch` and `git merge`. If the merging utility cannot take care of everything, you'll need to handle the files manually. 

####2. Checkout the Qt4 branch
There are several development branches for RTXI. The branch for RTXI 2.0, called `qt4`, contains the kernel-patching script. The name, `qt4`, refers to the transition from Qt3 in RTXI 1.x to Qt4 in version 2.x. 
````
  $ cd rtxi
  $ git checkout qt4
````

####3. Install dependencies
Installing the real-time kernel requires packages not included in the default RTXI installation. The install dependencies script is contained in the `scripts/` folder of the Qt4 branch. 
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

![Kernel Config - Home](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/kernel-config-home.png)

The format for this dialog is as follows:
* A `*` by a module means the module will be built into the kernel by default.
* A `M` means the module will be built such that the user can load it when desired. 
* If the field is empty, the module is disabled. 

Use the left/right arrow keys to navigate through the bottom menu (`< Select >`, `< Exit >`, and `< Help >`) and the up/down keys to move the configuration menu. 

To enter a subdirectory, highlight `< Select >` on the bottom menu and hit `ENTER`. To exit a subdirectory to the parent directory, move to `< Exit >` and hit `ENTER`. To change an config option, navigate to it using the up/down arrow keys and hit `SPACE`. Choosing `< Exit >` at the top-level menu will exit the config window and prompt you to save changes. 

During this step, you will need to configure four things: 
#####1. Analogy drivers
From the top menu, follow this path:  
--> Real-Time sub-system  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Drivers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Analogy   

![Kernel Config - Drivers](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/kernel-config-drivers.png)

Select `*` for all items in this list and then return to the top-level menu.

#####2. Processor
--> Processor type and features  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Processor family  

![Kernel Config - Processor](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/kernel-config-processor.png)

The setting you choose here depends on your processor type. Configure as follows: 
<ol> 
<li>If you have a Pentium 4, select `Intel P4`.  </li>
<li>If you have an i3, i5, or i7, select `Core 2/newer Xeon`.  </li>
<li>If you are unsure, email your processor info (the terminal output from step 0) to <a href="mailto:help@rtxi.org">help@rtxi.org</a>.  </li>
</ol>

Once done, return to the top-level menu. 

#####3. Power management
These settings refer to system configurations that could potentially interrupt the real-time framework. Disable them.  
--> Power Management and ACPI options  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Suspend to RAM - disable  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Hibernation - disable  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> ACPI Support  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Processor - disable  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Frequency Scaling - disable  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> CPU Idle PM support - disable  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> CPU Idle Driver for Intel - disable  

![Kernel Config - Power](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/kernel-config-power.png)

>Note: for 32-bit systems, CONFIG_CC_STACKPROTECTOR should also be disabled. 

Return to the top-level menu.

#####4. Device Drivers
--> Device Drivers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Staging Drivers  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--> Data Acquisition (comedi) - disable  

![Kernel Config - Drivers](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/kernel-config-drivers.png)

Return to the top-level menu. 

![Kernel Config - Exit](https://raw.githubusercontent.com/RTXI/tutorials/master/images/patch_rt_kernel/kernel-config-exit.png)

These are all the needed kernel modifications. Exit again. You will be prompted to save the config file. Do so. Once saved, the kernel will begin to compile. The process will take a while. 

####5. Boot into the real-time kernel.

Reboot your machine. In the GRUB bootloader, you will see a new option that uses a kernel called '3.8.13-xenomai-2.6.3'. This is your new kernel. Select it to boot into your system. Sometimes, GRUB is configured to skip showing the menu. In that case, hold `SHIFT` while booting to display it.

**Note:** If your distribution uses a kernel newer than 3.8.13, it may hide the patched kernel in a submenu for older kernels. This is known to happen in Ubuntu, but behavior may differ in different Linux distributions. 

Once you've logged in, you can check your loaded kernel from the command line by using:
````
$ uname -r
````

> Tip: To avoid having to specify which kernel to boot into at startup, edit the grub default settings, often found in /etc/default/grub and then run `sudo update-grub`. Documentation is available online if you don't know how to do this.

####6. Run stress test. 

To ensure the kernel is functioning properly, run the stress test packaged with Xenomai. Go to the `rtxi/scripts` directory from before and run:
````
$ sudo bash test_rt_kernel.sh
````

Let the test run for 10 minutes. Make sure the latency average is around 10 us and the number of overruns at zero. Overruns refer to the number of times the process being executed in the real-time event loop takes more time than is available, 'overrunning' into the time for the following process. This **must** be zero. Otherwise, the kernel is not reliably running in real time. 

These instructions should correctly install the real-time kernel. If you encounter errors, contact us at <info@rtxi.org>