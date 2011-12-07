In order to run the code on the Nao robot there are a few dependencies that must be installed first. 

Unfortunately, due to the way the Nao OS is setup, installing external packages can be tedious. We have provided some scripts to help facilitate the process. This page will go over what these scripts are actually doing and how to use them.

## Flash the USB Stick

1. Download the [Nao OS Robocup Image](http://users.aldebaran-robotics.com/) from Aldebaran. This release has been tested for version 1.10.52 of the Nao OS.

2. Use the `$NaoqiSDK/bin/flash_usbstck` utility provided by Aldebaran to copy the image to the USB stick.

3. Place the USB stick back into the robot and boot the robot. After it has booted completely shut down the robot and remove the USB stick. (This is done to allow the dual partition system that Aldebaran uses to be setup correctly before we install our software.)

_NOTE:_ You should already have the `NaoqiSDK` and `NaoqiCTC` enviornment variables [[setup | Setup Development Workstation]] on your development computer.

## Install Script

In the `UPennalizers/Install` directory there is a script called _install_nao.sh_. This is a shell script that should work for any Unix based OS. To execute it:
```shell
cd UPennalizers/Install
./install_nao.sh <path/to/usb/root/partition> <path/to/usb/user/partition>
```

The Nao OS is installed on the USB stick in two separate partitions. The _root_ partition that contains the system files and the _user_ partition that contains the home directories for the users. `<path/to/usb/root/partition>` and `<path/to/usb/user/partition>` refer to these partitions respectively.

__IMPORTANT:__ Make sure you _Safely Remove_ the drive.

### The script is performing the following actions:

1. Creates the `/usr/local` directory in the _root_ partition.
1. Copies the contents of `UPennalizers/Install/dependencies/usr/local` into the new `/usr/local` directory. Including but not limited to:
    * Pre-compiled Lua executable and library files
    * [espeak](http://espeak.sourceforge.net/) executable.
1. Copies the contents of `UPennalizers/Install/dependencies/etc` into the `/etc` directory of the _root_ partition. Including but not limited to:
    * Example `/etc/network/interfaces` configurations
    * Startup script for the UPennalizers code to `/etc/rc5.d`
    * Default _ssh_ configuration files
    * Example `wpa_supplicant.conf`
1. Copies the remaining contents to `UPennalizers/Install/dependencies/usr` to the _root_ partitions `/usr` directory. Including but not limited to:
    * The [screen](http://www.gnu.org/s/screen/) executables
    * A number of pre-compiled libraries (for Lua, X11, espeak and more)
    * The `share` directory contents for espeak and X11
1. Finally, the option to remove `connman` and `naopathe` from automatically starting on boot.
    * _connman_ is a network configuration program installed by Aldebaran. We recommend doing this and to configure network configuration through the `/etc/network/interfaces` file as shown [[here | Networking]].
    * _naopathe_ is the webpage interface provided by Aldebaran. We have found this to take up a lot of the robots CPU resources and recommend removing it from automatically starting.


## Nao Wrists

The Nao get-up routines will only work if the wrists are taped in the correct way.

Tape the wrists so that the seams on the forearm and hand match up, with the palms facing inwards. 

 

<p align="center">
<img width="405px" width="228px" src="http://www.seas.upenn.edu/~robocup/files/taped_wrists_side.jpg"/>
<img width="405px" width="228px" src="http://www.seas.upenn.edu/~robocup/files/taped_wrists_top.jpg"/>
<br>When taped, the Nao wrists should look like this (the pictures were taken while all joints were zeroed).
</p>

## Networking

You may also need to setup the network configuration for your Nao. We recommend following the instructions [[here | Networking]] for configuring the network interfaces.


# Running the code

Running the code on the Nao is a little cumbersome because of the NaoQi process.

<ol>
<li>First start the NaoQi process in a screen:
```shell
screen -S naoqi
/opt/naoqi/bin/naoqi
```
You can press the key combination CTRL+A+D to detach the screen.
<li>Start the cognition process:
```shell
screen -S cog
cd ~/Player
lua run_cognition.lua
```
</ol>

<b>NOTE:</b> Currently, when the NaoQi process is killed the espeak process is still running and you cannot restart NaoQi until it is killed. To do so just run `killall espeak` before restarting NaoQi.


## Nao Camera

There are a few quirks with the camera driver that you may run into:

<b>The images from the camera are all green (red or blue) tinted:</b> The firmware provided by Aldebaran for the camera do a color calibration when they are started. If, when the camera is started (this is the camera firmware, not our code/driver), a large portion of the field of view is taken up by a bright color (e.g. the robot is looking strait down at the green field) then the calibration will cause the images to all have the color tint.

The best way to avoid this is to cover the camera with a black cloth when starting the robot (or restarting the camera module). If you notice the color tint you can either restart the robot or restart the camera module as shown below.


<b>run_cognition has a Segmentation Fault when loading the camera driver:</b> This can happen if the process is interrupted (<CTRL>+C) while loading the camera driver, to avoid it do not attempt to kill and process using the camera while the camera is still initializing. To fix it either restart the robot or restart the camera module as shown below.

### Restart the Camera Module

If you want just restart the camera module instead of restarting the whole robot do the following:
```shell
su
rmmod lxv4l2
modprobe lxv4l2
exit
```


<!--
## Under Construction ##
#UPennalizers RoboCup 2011 Open Source Release}
##Introduction
  This code release has support for both Linux (Ubuntu 9.10) and MacOS.

##Getting Started
  In order to get the software to work on your machine there are a few packages that you must download and install first.


* Download and install Lua 5.1
 * You can download Lua here: http://www.lua.org
* Download and install Boost C++ Libraries. This will depend on which version of the code you will use:
 * Nao  
    If you are going to be using the Nao, download the latest SDK provided by Aldebaran through their download center. Create a link in */usr/local/include/* to the boost folder in the SDK. This will also work with the Webots simulation if you wish to use it.
  * Webots  
    If you are going to be using just the Webots simulation (and not the Nao), download the latest version of Boost here:  
        http://www.boost.org  
        Create a link to the Boost header files *boost\_1\_43\_0/boost* (your version may differ) in the */usr/local/include/* directory.

* Download and install cmake

###Setting Up Webots
    If you are interested in using the Webots Nao Simulator then you must also do the following.

    \begin{itemize}
      \item Download and install Webots
      \begin{itemize}
        \item You can download Webots for Linux or MacOS here: \\
          \texttt{http://www.cyberbotics.com}
        \item Install Webots in the \texttt{/usr/local/} directory. 
        \item Create a link to the \texttt{webots} executable in \texttt{/usr/local/bin/}
        \item NOTE: You do not need a license to run our code release. The demo version is all that is required.
      \end{itemize}
      \item Create a link to the \texttt{WebotsController} we provided in the \\
        \texttt{webots/projects/contests/robotstadium/controllers/} directory:
      \begin{itemize}
        \item First create a backup of the original \texttt{nao\_team\_0} directory.
        \item Create a link to the \texttt{WebotsController} directory named \texttt{nao\_team\_0}
        \item Do the same for \texttt{nao\_team\_1} if you want the code to be used for both teams, otherwise it will run the default controller.
      \end{itemize}
    \end{itemize}


##Code Structure
  
  The code is divided into two main components: high and low level processing. The low level code is mainly written in C/C++ and compiled into libraries that have Lua interfaces. These libraries are used mainly for device drivers and anything designed to execute quickly (e.g. image processing and forward/inverse kinematics calculations). The high level code is mainly scripted Lua. The high level code includes the robots behavioral state machines which use the low level libraries.
  The following will contain a brief description of the code following the provided directory structure. The low level code is rooted at the Lib directory and the high level code is rooted at the Player directory.
  
###Low Level *./Lib*

    \begin{description}

      \item \texttt{Platform} \\ 
        There are three directories contained here, one corresponding to the three robot platforms supported. The code contained in these directories is everything that is platform dependent. This includes the robots forward/inverse kinematics and device drivers for controlling the robots sensors and actuators. All of the libraries have the same interface to allow you to just drop in the needed libraries/Lua files without changing the high level behavioral code. The directory trees for each platform (Webots/Nao) are the same:

      \begin{description}
        \item \texttt{Body} \\
          Body contains the device interface for controlling the robot&amp;amp;#39;s sensors and actuators. This includes controlling joint angles, reading IMU data, etc. 
        \item \texttt{Camera} \\
          Camera contains the device interface for controlling the robots camera.
        \item \texttt{Kinematics} \\ 
          Kinematics contains library for computing the forward and inverse kinematics of the robot.
      \end{description}
      \item \texttt{ImageProc} \\
        This directory contains all of the image processing libraries written in C/C++: Segmentation and finding connected components.
      \item \texttt{Util} \\
        These are all of the C/C++ utility function libraries. 
      \begin{description}
        \item \texttt{CArray} \\
          CArray allows access to C arrays in Lua.
        \item \texttt{Shm} \\
          Shm is the Lua interface to Boost shared memory objects (only used for the Nao).
        \item \texttt{Unix} \\
          This library provides a Lua interface to a number of important Unix functions; including time, sleep, and chdir to name a few. 
        \item \texttt{NaoQi} \\
          This contains the custom NaoQi module allowing access to the Nao device communication manager in Lua.
      \end{description}
    \end{description}


###High Level *./Player*
  
    \texttt{player.lua} is the main entry point for the code and contains the robot&amp;amp;#39;s main loop.
    
    \begin{description}
      \item \texttt{BodyFSM} \\
        The state machine definition and states for the robot body are found here. These robot states include spinning to look for the ball, walking toward the ball and kicking the ball when positioned.  
      \item \texttt{Config} \\
        This directory contains the only high level platform dependent code, in the form of configuration files. \texttt{Config.lua} links to other environment-dependent configuration files, where the walk parameters, camera parameters and the names of the device interface libraries to use are all defined. 
      \item \texttt{Dev} \\
        This directory contains the Lua modules for controlling the devices (actuators/sensors) on the robot.
      \item \texttt{Data} \\
        This directory contains any logging information produced. Currently this is only in the form of saved images.
      \item \texttt{HeadFSM} \\
        The head state machine definition and states are located here. The head is controlled separately from the rest of the body and transitions between searching for the goals, searching for the ball, and tracking the ball once found.
      \item \texttt{Lib} \\
        Lib contains all of the compiled, low level C libraries and Lua files that were created in \texttt{./Lib}.
      \item \texttt{Motion} \\
        Here is where all of the robot&amp;amp;#39;s motions are defined. It contains the walk and kick engines along with keyframe motions used for the get-up routines.
      \item \texttt{Util} \\
        Utility functions are located here. The base finite state machine description and a Lua vector class are defined here.
      \item \texttt{Vision} \\
        The main image processing pipeline is located here. It uses the output from the low level image processing to detect objects of interest (ball, goals, lines, spot, and landmarks).
      \item \texttt{World} \\
        This is the code relating to the robots world model.
    \end{description}

##Compiling

  There are three phases for getting the code running. The first is compiling all the necessary C/C++ libraries and the NaoQi module (if needed). The second is `setup&amp;amp;#39;, which consists of copying the necessary low level libraries and Lua files from the \texttt{./Lib} directory to the \texttt{./Player/Lib} directory so they can be used by the high level code. The final set is installing. This is only necessary for the Nao. If you are only using the Webots simulator you will not have to install anything. We provide Makefiles and scripts to complete all of these tasks assuming you have all external dependencies installed correctly.

  \begin{description}
    \item \texttt{Webots} \\
      Use the following command from the \texttt{./Lib} directory to setup Webots: \\
      \texttt{\$ make setup\_webots}
    \item \texttt{Nao} \\
      \begin{enumerate}
        \item Download the SDK, CTC and the latest opennao OS image tool from the download center provided by Aldebaran, and make sure that NaoqiCTC and NaoqiSDK are declared in \texttt{\textasciitilde /.bashrc}\\
        \texttt{\$ echo "export NaoqiCTC=<path\_to\_CTC>" >> \textasciitilde/.bashrc}\\
        \texttt{\$ echo "export NaoqiSDK=<path\_to\_sdk>" >> \textasciitilde/.bashrc}
        \item Shut off the Nao and remove the headpiece. Take the USB drive from the robot and mount it on your computer.
        \item Use the \texttt{flash-usbstick} tool provided in the Aldebaran SDK to install a clean version of the OS onto the USB drive.\\
        \texttt{\$ <path\_to\_sdk>/bin/flash\_usbstick <path\_to\_opennao\_image>}
        \item Once complete, replace the USB drive in the robot. Start the robot and wait for it to completely boot. Then shut the robot down and remove the USB drive.
        \item Remount the USB drive on your computer and note the path to the USB root partition and the user partition on the drive.  The root partition will have many more folder in it, like \texttt{bin}, \texttt{dev}, and \texttt{home}. 
        \item From the \texttt{./Install} directory, run the \texttt{install\_nao.sh} script: \\
          \texttt{\$ ./install\_nao <path/to/usb/root/partition> <path/to/usb/user/partition>}\\
        Install Matlab and make sure to remove \texttt{connman} and \texttt{naopathe}.  
        \item After the script completes place the USB drive back into the robot. Replace the headpiece and turn the robot on.
        \item The robot will boot and start running the Player code. Tap the chest button to calibrate it, and then press it for three seconds to put the robot into ready.  Press the chest button to transition into ready and then again to move into the normal body state machine (searching for the ball, kicking, etc), called playing. From here, button presses will transition the robot from playing to penalize (sitting) and vica versa, indefinitely.
      \end{enumerate}
  \end{description}

##Running the Code

  \begin{description}

    \item \texttt{SSHing into the robot}\\
    To access the robot through wireless, ssh into \texttt{nao@192.168.0.101} using the password \texttt{nao}.

    \item \texttt{Running Naoqi/The $100$Hz Process}
    \begin{description}
      
      \item \texttt{Aldebaran vs UPennalizers NaoQi}\\
      There are two versions of the naoqi process that can be run: a version that runs Aldebaran code and a version that runs UPennalizers code.  To run UPennalizers code, \texttt{/home/nao/naoqi/preferences/autoload.ini} should look like the following:\\\\
      \texttt{$[$core$]$\\albase\\\\$[$extra$]$\\devicecommunicationmanager\\dcmlua\\\\$[$remote$]$}\\\\
      Removing \texttt{autoload.ini} will allow Aldebaran&amp;amp;#39;s naoqi to run.  \\
      
      \item \texttt{Separating NaoQi and other Modules}\\
      The naoqi process updates at $100$Hz, and includes the Body, Head, and Game state machines as well as all of the Motion updates and calibration.  For testing purposes, the naoqi process, which takes a long time to start, can be separated from these other modules to decrease re-start time.
      \begin{itemize}
        \item Symlink \texttt{player.lua} to \texttt{main.lua} and run\\
        \texttt{\$ /opt/naoqi/bin/naoqi -v}\\
        to run all of the modules inside naoqi and ensure an update rate of $100$Hz.\\
        \item Symlink \texttt{player.lua} to \texttt{empty.lua} and run\\
        \texttt{\$ /opt/naoqi/bin/naoqi -v}\\
        In \texttt{Player} run\\
        \texttt{\$ lua run\_main.lua}\\
        so that you only need to restart \texttt{run\_main.lua} to try new code.  
      \end{itemize}
    
      \item \texttt{eSpeak} \\
      eSpeak is run as a background process when naoqi runs, so it does not get killed if you kill naoqi.  To restart naoqi successfully, you must also stop the eSpeak process\\
      \texttt{\$ killall espeak}
    \end{description}

    \item \texttt{Running Vision/The $30$Hz Process}\\
    This process includes all of the image processing, the World code, and the Team code.  It also runs GameControl.\\
    Make sure you are in the \texttt{Player} directory, then run\\
    \texttt{\$ lua run\_vision}

    \item \texttt{Re-Making/Updating the code}
    \begin{description}

      \item \texttt{Naoqi}\\
      From the \texttt{./Lib} folder\\
      \texttt{\$ make naoqi}\\
      Then, copy \texttt{./Lib/NaoQi/build/sdk/lib/naoqi/libdcmlua.so} into \texttt{/home/nao/naoqi/lib/naoqi}

      \item \texttt{Remaining Libraries/Lua}\\
      Again, make sure you are in \texttt{./Lib}\\
      \texttt{\$ make setup\_nao}\\
      Now, the libraries in \texttt{Player/Lib} are updated so that copying the entire \texttt{Player} directory onto the robot will run the newly compiled code. 
-->

