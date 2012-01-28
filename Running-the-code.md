Currently, due to different low level controller from hardware, running the code on different platform has slightly different process.

## Running the code on Nao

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


## Running the Code on DARwIn-OP