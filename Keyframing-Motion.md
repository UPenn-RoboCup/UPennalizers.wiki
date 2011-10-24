Keyframes are ways to mapping and interpolating servo motor positions to create uniform robotic motion.  Our robot uses keyframes in its getup motions and, previously, in our kicks.

Keyframes are generated using the **gen_motion.lua** file in the Player folder and may be tested using the **test_keyframe.lua** or **test_keyframe2.lua** files.  (See below for syntax)

## Commands
<table border="1" align="center">
<tr>
<th>Key</th>
<th>Action</th>
<tr>
<td>+</td><td>increases the move resolution</td>
</tr><tr>
<td>-</td><td>decreases the move resolution</td>
</tr><tr>
<td>Space</td><td>toggles the hardness of the entire robot</td>
</tr><tr>
<td>1</td><td>toggles right leg hardness</td>
</tr><tr>
<td>2</td><td>toggles left leg hardness</td>
</tr><tr>
<td>3</td><td>toggles right arm hardness</td>
</tr><tr>
<td>4</td><td>toggles left arm hardness</td>
</tr><tr>
<td>h</td><td>display help dialog</td>
</tr><tr>
<td>Enter</td><td>saves the current joint angles</td>
</tr><tr>
<td>\\</td><td>removes the last recorded frame</td>
</tr><tr>
<td>Esc</td><td>generates the keyframe and exits</td>
</tr>
</table> 



## Joint Names -> Joint Key Commands

The **joint key commands** below will move the joints one way; using **SHIFT+command** will move it the other way.

* HeadYaw -> z
* HeadPitch -> x
* LShoulderPitch -> q
* LShoulderRoll -> w
* LElbowYaw -> e
* LElbowRoll -> r
* LHipYawPitch -> t
* LHipRoll -> a
* LHipPitch -> s
* LKneePitch -> d
* LAnklePitch -> f
* LAnkleRoll -> g
* RHipYawPitch -> y
* RHipRoll -> u
* RHipPitch -> i
* RKneePitch -> o
* RAnklePitch -> p
* RAnkleRoll -> j
* RShoulderPitch -> k
* RShoulderRoll -> l
* RElbowYaw -> n
* RElbowRoll -> m

## Testing Keyframes

**test_keyframe.lua** runs through the entire frame at real speed.  **test_keyframe2.lua** has the ability to run one frame at a time.  For both of these scripts, the syntax is:

> lua test\_keyframe.lua  _filename_