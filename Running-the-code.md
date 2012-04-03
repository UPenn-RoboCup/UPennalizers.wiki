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

<b>NOTE:</b> Currently, when the NaoQi process is killed the espeak process is still running and you cannot restart NaoQi until it is killed. To do so just run `killall espeak` before restarting NaoQi.


## Running the Code on DARwIn-OP
<ol>
<li> Start Dynamixal communication process
```shell
screen -S dcm
cd ~/UPennalizers/Player/Lib
lua run_dcm.lua
```
<li> Start the cognition process
```shell
screen -S vcm
cd ~/UPennalizers/Player
lua run_cognition.lua
```
<li> Start player or testing script
```shell
screen -S player
cd ~/UPennalizers/Player
lua player.lua
```
</ol>