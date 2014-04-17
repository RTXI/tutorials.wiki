[[Back|Home]]

The following instructions are provided in the event that you can not use the Live USBs or prefer to customize your system even further. We encourage you to use Scientific Linux as your Linux distribution.

**Note:** This guide is for installing RTXI 2.0. It is currently being debugged and will be released when ready. The source code is available in the Qt4 branch of the RTXI repository. 

####1. Install a clean version of Scientific Linux using Live CD (links below).

Be sure to choose the appropriate 32 or 64-bit version and note the
username and password you set at installation.

[Scientific Linux 6.5 (32 Bit)](http://ftp1.scientificlinux.org/linux/scientific/livecd/65/i386/SL-65-i386-2014-02-06-LiveCD.iso)  
[Scientific Linux 6.5 (64 Bit)](http://ftp1.scientificlinux.org/linux/scientific/livecd/65/i386/SL-65-i386-2014-02-06-LiveCD.iso)

In general, if your system has ~4 Gb RAM or more, use the 64 Bit version. 

If you prefer to use Ubuntu, you can download the Ubuntu 12.04 (Precise Pangolin) Live CDs. Future RTXI development does not involve extending support to other Linux distributions, but determined users with ample time and adequate experience for troubleshooting are free to try them.  

[Ubuntu 12.04 (32-bit)](http://releases.ubuntu.com/precise/ubuntu-12.04.4-desktop-i386.iso)  
[Ubuntu 12.04 (64-bit)](http://releases.ubuntu.com/precise/ubuntu-12.04.4-desktop-amd64.iso)  

####2. Log into the freshly installed distribution and clone the RTXI repository. This will download the installation scripts for setting up a real-time kernel and installing RTXI.
````
  $ git clone https://github.com/RTXI/rtxi.git
````

####3. Change into the new directory and then into the scripts directory.
````
  $ cd ~/rtxi/scripts
````

Scripts are files ending with the extension ".sh".

####4. Install the dependencies for RTXI (may request password).
````
  $ ./install_dependencies.sh
````

####5. Download, compile, and install the real-time Xenomai-enabled kernel.
This script may take up to an hour to complete depending on your system. By default, this script is setup to utilize the maximum number of cpus. 
````
  $ ./install_rt_kernel.sh
````
Note: Your system will reboot into the newly installed real-time kernel automagically once execution completes.

####6. Compile and install RTXI (may request password). The installation process will ask you to select your real-time kernel configuration and the drivers you wish to use. By default, you should select option 1 to
install RTXI for Xenomai and Analogy. 
````
  $ ./install_rtxi.sh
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