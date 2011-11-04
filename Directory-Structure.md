The code is divided into two main components: high and low level processing. The low level code is mainly written in C/C++ and compiled into libraries that have Lua interfaces. These libraries are used mainly for device drivers and anything designed to execute quickly (e.g. image processing and forward/inverse kinematics calculations). The high level code is mainly scripted Lua. The high level code includes the robots behavioral state machines which use the low level libraries.

The following will contain a brief description of the code following the provided directory structure. The low level code is rooted at the _Lib_ directory and the high level code is rooted at the _Player_ directory.

### Low Level (_Lib_)

<ul type="none">
  <li> <b>Platform</b> - There are three directories contained here, one corresponding to the three robot platforms supported. The code contained in these directories is everything that is platform dependent. This includes the robots forward/inverse kinematics and device drivers for controlling the robots sensors and actuators. All of the libraries have the same interface to allow you to just drop in the needed libraries/Lua files without changing the high level behavioral code. The directory trees for each platform (Webots/Nao) are the same:</li>
    <ul type="none">
    <li><b>Body</b> - Body contains the device interface for controlling the robot's sensors and actuators. This includes controlling joint angles, reading IMU data, etc.
    <li> <b>Camera</b> - Camera contains the device interface for controlling the robots camera.
    <li> <b>Kinematics</b> - Kinematics contains library for computing the forward and inverse kinematics of the robot.
    </ul>
  <li> <b>ImageProc</b> - This directory contains all of the image processing libraries written in C/C++: Segmentation and finding connected components.
  <li> <b>Util</b> - These are all of the C/C++ utility function libraries.
    <ul type="none">
    <li> <b>CArray</b> - CArray allows access to C arrays in Lua.
    <li> <b>Shm</b> - Shm is the Lua interface to Boost shared memory objects (only used for the Nao).
    <li> <b>Unix</b> - This library provides a Lua interface to a number of important Unix functions; including time, sleep, and chdir to name a few.
    </ul>
  <li> <b>NaoQi</b> - This contains the custom NaoQi module allowing access to the Nao device communication manager in Lua.
</ul>

### High Level (_Player_)

_player.lua_ is the main entry point for the code and contains the robot's main loop.

<ul type="none">
  <li> <b>BodyFSM</b> - The state machine definition and states for the robot body are found here. These robot states include spinning to look for the ball, walking toward the ball and kicking the ball when positioned.
  <li> <b>Config</b> - This directory contains the only high level platform dependent code, in the form of configuration files. \texttt{Config.lua} links to other environment-dependent configuration files, where the walk parameters, camera parameters and the names of the device interface libraries to use are all defined.
  <li> <b>Dev</b> - This directory contains the Lua modules for controlling the devices (actuators/sensors) on the robot.
  <li> <b>Data</b> - This directory contains any logging information produced. Currently this is only in the form of saved images.
  <li> <b>HeadFSM</b> - The head state machine definition and states are located here. The head is controlled separately from the rest of the body and transitions between searching for the goals, searching for the ball, and tracking the ball once found.
  <li> <b>Lib</b> - Lib contains all of the compiled, low level C libraries and Lua files that were created in \texttt{./Lib}.
  <li> <b>Motion</b> - Here is where all of the robot's motions are defined. It contains the walk and kick engines along with keyframe motions used for the get-up routines.
  <li> <b>Util</b> - Utility functions are located here. The base finite state machine description and a Lua vector class are defined here.
  <li> <b>Vision</b> - The main image processing pipeline is located here. It uses the output from the low level image processing to detect objects of interest (ball, goals, lines, spot, and landmarks).
  <li> <b>World</b> - This is the code relating to the robots world model.
</ul>

