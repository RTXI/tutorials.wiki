[[Back|Home]]

The following instructions are provided in the event that you can not use the Live USBs or prefer to customize your system even further. These steps will install RTXI on a new system. 

**Note:** This guide is for installing RTXI 2.0. It is currently being debugged and will be released when ready. The source code is available in the Qt4 branch of the RTXI repository. 

####1. Install a clean version of Ubuntu 14.04 using a Live CD (links below).

Be sure to choose the appropriate 32 or 64-bit version and note the username and password you set at installation. In general, if your system has ~3 Gb RAM or more, use the 64-bit version. 

Future RTXI development does not involve extending support to other Linux distributions, but determined users with ample time and adequate experience for troubleshooting are free to try them.  
  
[Debian 7.6.0 (64-bit)](http://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-7.6.0-amd64-gnome-desktop.iso)  
[Debian 7.6.0 (32-bit)](http://cdimage.debian.org/debian-cd/current-live/i386/iso-hybrid/debian-live-7.6.0-i386-gnome-desktop.iso)

[Ubuntu 14.04.1 (64-bit)](http://releases.ubuntu.com/14.04.1/ubuntu-14.04.1-desktop-amd64.iso)  
[Ubuntu 14.04.1 (32-bit)](http://releases.ubuntu.com/14.04.1/ubuntu-14.04.1-desktop-i386.iso)  

**Note:** If you do not want to change your current distribution, you may skip this step. We encourage you to use Debian.

###Install the Real-Time Kernel
For more detailed instructions on steps 2-5, see [our separate tutorial](https://github.com/RTXI/tutorials/wiki/How-to-Patch-the-Realtime-Kernel).

####2. Log into the freshly installed distribution and clone the RTXI repository.  
This will download the installation scripts for setting up a real-time kernel and installing RTXI.
````
  $ git clone https://github.com/RTXI/rtxi.git
````

####3. Change into the new directory and then into the scripts directory.
````
  $ cd ~/rtxi/scripts
````

Scripts are files ending with the extension ".sh".

####4. Install the dependencies for RTXI (may request password).
````
  $ sudo bash install_dependencies.sh
````

####5. Download, compile, and install the [real-time Xenomai-enabled kernel](https://github.com/RTXI/tutorials/wiki/How-to-Patch-the-Realtime-Kernel).  

If you **do not want real-time performance**, you may skip this step. This script may take up to an hour to complete depending on your system. 

This is the most time-consuming step in the process. Look [here](https://github.com/RTXI/tutorials/wiki/How-to-Patch-the-Realtime-Kernel) for detailed instructions for this step. 

Note: Your will need to reboot your system after this step. In the GRUB menu, select the newly compiled and installed kernel, called `3.8.13-xenomai-2.6.3`. 

####6. Compile and install RTXI (may request password).  
The installation process will ask you to select your real-time kernel configuration and the drivers you wish to use. By default, you should select option 1 to install RTXI for Xenomai and Analogy. Option 2 selects POSIX, which is for running RTXI on non-real-time systems.
````
  $ sudo bash install_rtxi.sh
````

####7. (OPTIONAL) If you need DYNAMO, you will need to compile the DYNAMO translation utility.
````
  $ sudo apt-get install mlton
  $ cd /rtxi/dynamo
  $ mllex dl.lex
  $ mlyacc dl.grm
  $ mlton dynamo.mlb
  $ sudo cp dynamo /usr/bin
````
####8. Run RTXI. You may be asked for your password.
````
  $ sudo rtxi
````