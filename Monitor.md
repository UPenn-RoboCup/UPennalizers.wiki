**Motivation:** It is helpful to be able to visualize where the ball and goal are to detect mistakes. 

**Brief Description:** Monitor obtains information about the ball and goal. It then draws a circle around the ball and a rectangle around the post. It will draw one or two rectangles based on whether the robot can see one or two posts. Monitor also draws a line on top of the rectangle if there is one post or draws a line between the two rectangles if there are two posts. 

**How to run Monitor:** 

On the robot: run naoqi and cognition and then run run_monitor.lua on the robot

On your computer: run MonitorNet.m on your machine.  If you are getting the error message 'Empty monitor struct!' then open MonitorNet.m and make sure teamNumbers and player2track (this is the player number) are set correctly. 

**How to Add new Detection Indicators to the code:**

First check if the thing you want to indicate(for example, the ball or the goal) is detected. If so, get the information of the thing from Broadcast.lua by setting a new variable equal to Broadcast's variable. Then use this information to draw circles or rectangles or lines on the third graph.

In Monitor, there are 4 types of post, type 0 is undefined, type 1 is a left post, type 2 is a right post, and type 3 is two posts. The difference between the posts can be seen visually: type 0 is just a rectangle, type 1 has a rectangle with a line going right, type 2 has a rectangle with a line going left, and type 3 has two rectangles with a line connecting them. 


**Running Monitor with Webots**

First things first, you should double check the robot and team ID assigned by our Webots scripts. Files with very descriptive names detailing these should be found in `/dev/shm`. You should be able to run an `ls` on that directory for more information.

Once you find the numbers (they show up as 264 on my machine, implying "team 26, ID 4". This is set in the .wbt file you run with webots), you can run `Monitor(<team number>,<player ID>)`. You can track multiple players with the following syntax: `Monitor(<team number>,<[player ID1,player ID2,...]>)`.