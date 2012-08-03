Currently, due to different low level controller from hardware, running the code on different platform has slightly different process.

## Running the code on Nao

Running the code on the Nao is a little cumbersome because of the NaoQi process.

<ol>
<li>First start the NaoQi process in a screen:
```shell
screen -S naoqi
/opt/naoqi/bin/naoqi
```
Once you see 
```shell
End loading libraries
```
Make sure the robot is kneeling and upright, then tap the chest button once to calibrate.  The robot should say 'calibrating' and move into its 'relax' position.  The rest of the player code should start running at this point.  

You can press the key combination CTRL+A+D to detach the screen.
<li>Start the cognition process:
```shell
screen -S cog
cd ~/Player
lua run_cognition.lua
```
</ol>

<b>NOTES:</b> 
<ol>
<li>Currently, when the NaoQi process is killed the espeak process is still running and you cannot restart NaoQi until it is killed. To do so just run `killall espeak` before restarting NaoQi.
<li>When the robot starts up, it will already be running naoqi in the background and cognition in a screen.  to stop the naoqi process:
```shell
nao stop
killall espeak
```
check to see if cognition is running in a screen using `screen -ls` .  If it is, then use
```shell
screen -r
CTRL-C
```
to stop it.
</ol>


## Running the Code on DARwIn-OP
<ol> 
You should be in Player folder ( ~/UPennDev/Player), then do the following:
<li> Start Dynamixel communication process
```shell
screen -S dcm
lua run_dcm.lua
```
<li> Start the cognition process
```shell
screen -S vcm 
lua run_cognition.lua
```
<li> Start player or testing script
```shell
screen -S player
lua run_main_op.lua
```

OR

```shell
Press 's' & ENTER , shortkey replacing entire series of above 3 steps for running main player code.
Note: Not applicable in OpenSource2012 branch
```
</ol>