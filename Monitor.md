**Motivation:** It is helpful to be able to visualize where the ball and goal are to detect mistakes. 

**Brief Description:** Monitor obtains information about the ball and goal. It then draws a circle around the ball and a rectangle around the post. It will draw one or two rectangles based on whether the robot can see one or two posts. Monitor also draws a line on top of the rectangle if there is one post or draws a line between the two rectangles if there are two posts. 

**How to run Monitor:** 

In nao: 
killall screen 
killall espeak
killall naoqi
cd Player
screen -S naoqi

In naoqi: 
/opt/naoqi/bin/naoqi
*type control-A-D

Back to nao: 
screen -S cog

In cog: 
lua run_cognition.lua
*type control-A-D

Back to nao: 
lua run_monitor.lua
*type g g g 

On computer: 
cd ~/Documents/robocup/Lib/Util/Matlab 
make
matlab -nodesktop

In matlab: 
monitor


**How to Add new Detection Indicators to the code:**

First check if the thing you want to indicate(for example, the ball or the goal) is detected. If so, get the information of the thing from Broadcast.lua. Then use this information to draw circles or rectangles or lines on the third graph.

![Monitor](https://fling.seas.upenn.edu/~robocup/files/figures/type_2.jpg)
