The code is divided into two main components: high and low level processing. The low level code is mainly written in C/C++ and compiled into libraries that have Lua interfaces. These libraries are used mainly for device drivers and anything designed to execute quickly (e.g. image processing and forward/inverse kinematics calculations). The high level code is mainly scripted Lua. The high level code includes the robots behavioral state machines which use the low level libraries.

The following will contain a brief description of the code following the provided directory structure. The low level code is rooted at the _Lib_ directory and the high level code is rooted at the _Player_ directory.

### Low Level (_Lib_)

<ul type="none">
  <li> <b>Platform</b><blockquote>There are three directories contained here, one corresponding to the three robot platforms supported. The code contained in these directories is everything that is platform dependent. This includes the robots forward/inverse kinematics and device drivers for controlling the robots sensors and actuators. All of the libraries have the same interface to allow you to just drop in the needed libraries/Lua files without changing the high level behavioral code. The directory trees for each platform (Webots/Nao) are the same</blockquote>
    <ul type="none">
    <li><b>Body</b><blockquote>Body contains the device interface for controlling the robot's sensors and actuators. This includes controlling joint angles, reading IMU data, etc.</blockquote>
    <li> <b>Camera</b><blockquote>Camera contains the device interface for controlling the robots camera.</blockquote>
    <li> <b>Kinematics</b><blockquote>Kinematics contains library for computing the forward and inverse kinematics of the robot.</blockquote>
    </ul>
  <li> <b>ImageProc</b><blockquote>This directory contains all of the image processing libraries written in C/C++: Segmentation and finding connected components.</blockquote>
  <li> <b>Util</b><blockquote>These are all of the C/C++ utility function libraries.</blockquote>
    <ul type="none">
    <li> <b>CArray</b><blockquote>CArray allows access to C arrays in Lua.</blockquote>
    <li> <b>CUtil</b><blockquote>CUtil provides access to a few C functions such as, bitwise operations and _sizeof_. It also contains the serialization and de-serialization for C arrays.</blockquote>
    <li> <b>Shm</b><blockquote>Shm is the Lua interface to Boost shared memory objects.</blockquote>
    <li> <b>Unix</b><blockquote>This library provides a Lua interface to a number of important Unix functions; including time, sleep, and chdir to name a few.</blockquote>
    </ul>
  <li> <b>NaoQi</b><blockquote>This contains the custom NaoQi module allowing access to the Nao device communication manager in Lua.</blockquote>
</ul>

### High Level (_Player_)

_player.lua_ is the main entry point for the code and contains the robot's main loop.

<ul type="none">
  <li><b>BodyFSM</b><blockquote>The state machine definition and states for the robot body are found here. These robot states include spinning to look for the ball, walking toward the ball and kicking the ball when positioned.</blockquote>
  <li><b>Config</b><blockquote>This directory contains the only high level platform dependent code, in the form of configuration files. <tt>Config.lua</tt> links to other environment-dependent configuration files, where the walk parameters, camera parameters and the names of the device interface libraries to use are all defined.</blockquote>
  <li><b>Dev</b><blockquote>This directory contains the Lua modules for controlling the devices (actuators/sensors) on the robot.</blockquote>
  <li><b>Data</b><blockquote>This directory contains any logging information produced. Currently this is only in the form of saved images.</blockquote>
  <li><b>HeadFSM</b><blockquote>The head state machine definition and states are located here. The head is controlled separately from the rest of the body and transitions between searching for the goals, searching for the ball, and tracking the ball once found.</blockquote>
  <li><b>Lib</b><blockquote>Lib contains all of the compiled, low level C libraries and Lua files that were created in <tt>Lib</tt>.</blockquote>
  <li><b>Motion</b><blockquote>Here is where all of the robot's motions are defined. It contains the walk and kick engines along with keyframe motions used for the get-up routines.</blockquote>
  <li><b>Util</b><blockquote>Utility functions are located here. The base finite state machine description and a Lua vector class are defined here.</blockquote>
  <li><b>Vision</b><blockquote>The main image processing pipeline is located here. It uses the output from the low level image processing to detect objects of interest (ball, goals, lines, spot, and landmarks).</blockquote>
  <li><b>World</b><blockquote>This is the code relating to the robots world model and localization.</blockquote>
</ul>

