[[Back|Home]]

This is the installation process for RTXI 1.4. Due to its age, many libraries have become outdated/updated, and will cause errors that will prevent successful installation. These instructions were tested in Ubuntu 14.04.1. To install RTXI 1.4, follow these steps:

####1. Clone the RTXI GitHub repository. 
Skip this step if it is already done. If not, run:
````
$ git clone https://github.com/rtxi/rtxi.git
$ cd rtxi
````

If you don't have [git installed](https://github.com/RTXI/tutorials/wiki/Installing-Git) or [know how to use it](https://github.com/RTXI/tutorials/wiki/Basic-Git-Workflow), see our tutorials or any existing documentation online. 

####2. Run the `setup.sh` script.
Inside the `rtxi` directory, there is a file called `setup.sh`. It contains the information necessary to install RTXI on Ubuntu 14.04, 12.04, and 10.04. 
````
$ sudo bash setup.sh
````
This will run for a while, and you will be prompted for your password. While running, you will need to enter the mode in which you want to run RTXI. There are four:  

1. RTAI+Comedi
2. RTAI+Analogy
3. Xenomai+Analogy
4. POSIX (Non-RT)+Analogy

Note that options 1 and 2 are deprecated. Future versions of RTXI will all use Xenomai for the real-time kernel and Analogy for the drivers. The choice essential to two scenarios:

**A:** If you want a real-time system installed on a system running a Xenomai kernel, choose 3.  
**B:** If you do not have a Xenomai-based real-time system and want to simply install a non-real-time version of RTXI for debugging, etc., choose 4.  

If neither scenario fits your situation, remember that RTXI requires Xenomai (RTAI with old versions) to run in real-time. See our tutorial on [[how to patch a real-time kernel|How to Patch the Realtime Kernel]] with Xenomai.  

The script will take a while to install Qwt5, Qt3, and HDF5. 

####3. Run RTXI.
When the installation is complete, start RTXI by running:
````
$ rtxi
````

<!--
####1. Update your system and install packages:  
From the terminal, enter:  
````
  $ sudo apt-get update
  $ sudo apt-get upgrade
  $ sudo apt-get install gcc g++ automake libtool autoconf autotools-dev build-essential qt3-dev-tools libboost-dev libboost-program-options-dev libgsl0-dev bison flex libncurses5-dev qt3-dev-tools
````

####2. Download the Qwt library from SourceForge and install it:  
````
  $ wget http://sourceforge.net/projects/qwt/files/qwt/5.0.0/qwt-5.0.0.tar.bz2
  $ tar xf qwt-5.0.0.tar.bz2
  $ cd qwt-5.0.0
  $ qmake
  $ make
  $ sudo make install  
````
####3. Clone our GitHub repository:
We will use git to clone the repository into our home directory. Note that you will need to use git, so [[install|Installing Git]] it if you haven't already. See our other [[documentation|Home]] for assistance.
````
  $ cd ~
  $ git clone https://github.com/RTXI/rtxi.git
  $ cd rtxi
````
If you have already cloned our repository, the above step is not necessary. You may, though, want to pull in any changes from upstream. You can do with with: 
````
  $ git pull origin master
````
Note that this will fail if you have edited file on your machine, which will cause Git to try to 
####4. Edit the setup.sh file:
  This script will automate the installation process. As is, it depends on deprecated modules, so it needs to be edited to function properly. Feel free to use your favorite text editor. We will use gedit. 
````
  $ gedit setup.sh
````
Comment out the `libqwt5-qt3-dev` package on line 25. The line should now look like:
````
#sudo apt-get install automake libtool autoconf autotools-dev build-essential qt3-dev-tools libboost-dev libboost-program-options-dev libgsl0-dev bison flex libncurses5-dev libqwt5-qt3-dev
````  
Save your changes and exit the editor. 

####5. Edit the Makefile.am file:
Makefile.am uses a list of modules to compile and include into the base installation. As some of these modules no longer function properly, they must be removed. 

Open the file in your favorite editor:
````
  $ gedit plugins/Makefile.am
````
Once open, delete the lines that contain the the following packages:  

1. clamp_protocol
1. FIRwindow
2. siggen
3. wave_maker

The new makefile should look like this:
````
CLEANFILES = */*~
DISTCLEANFILES =
MAINTAINERCLEANFILES = Makefile.in

SUBDIRS = \
	amplifier_control/am_2400_commander \
	amplifier_control/axon_axopatch1d_commander \
	amplifier_control/axon_axopatch200_commander \
	amplifier_control/axon_multiclamp700_commander \
	analogy_device \
	comedi_device \
	comedilib_device \
	connector \
	data_recorder \
	dynamo_model_loader \
	IIRfilter \
	membrane_test \
	mimic \
	model_loader \
	neuron \
	ni_device \
	noisegen \
	oscilloscope \
	performance_measurement \
	system_control \
	synch \
	userprefs
````
When you remove wave_maker, be sure to delete the hanging forward slash on the new last line, 'userprefs.' 

Now, save your changes and exit the editor.

####6 Install RTXI:
With setup.sh and Makefile.am properly configured, install RTXI:
````
  $ ./setup.sh
````
This will run for a while, and you will be prompted for your password. While running, you will need to enter the mode in which you want to run RTXI. There are four:

1. RTAI+Comedi
2. RTAI+Analogy
3. Xenomai+Analogy
4. POSIX (Non-RT)+Analogy

Note that options 1 and 2 are deprecated. Future versions of RTXI will all use Xenomai for the real-time kernel and Analogy for the drivers. The choice essential to two scenarios:

**A:** If you want a real-time system installed on a system running a Xenomai kernel, choose 3.  
**B:** If you do not have a Xenomai-based real-time system and want to simply install a non-real-time version of RTXI for debugging, etc., choose 4.  

If neither scenario fits your situation, remember that RTXI requires Xenomai (RTAI with old versions) to run in real-time. See our tutorial on [[how to patch a real-time kernel|How to Patch the Realtime Kernel]] with Xenomai.

####7 Run RTXI:
Once installed successfully, simply run:
````
  $ sudo rtxi
````

RTXI is now running!
-->