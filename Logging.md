## Local Logging

The shared memory interface makes logging information very easy. It allows the user to log data without affecting the currently running system in any way. There is also the added benefit of being able to log data using your preferred language.

We use MATLAB as our main logging program. The main/important information we log is the information relevant to the vision processing subsystem. This information is used in training the [[colortables | Colortable (LUT)]] and in testing the vision processing algorithms offline. The data we record includes:

* Time Stamp
* Joint Angles
* IMU Data
* YUYV Image
* Currently Selected Camera 

To log this information locally you just need to copy over the _Lib/Util/Matlab_ directory over to the robot (or just compile it if you are using Webots). Then, open MATLAB from inside that directory and run _Logger_:
```matlab
>> Logger
```

The logger will save the current state information every few milliseconds into a MATLAB struct array, saving the struct after it has stored a set number of entries (~100) as <i>/tmp/log_\<timestamp\>.mat<i>.

## Remote Logging

In Development.