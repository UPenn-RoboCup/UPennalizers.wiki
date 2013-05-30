Keyframes are ways to mapping and interpolating servo motor positions to create uniform robotic motion.  Our robot uses keyframes in its getup motions and, previously, in our kicks.

Keyframes are generated using the **gen_motion.lua** file in the Player folder and may be tested using the **test_keyframe.lua** or **test_keyframe2.lua** files.  (See below for syntax)

## Commands
<table border="1" align="center">
<tr>
<th>Key</th><th>Action</th>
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

<table border="1" align="center">
<tr>
<th>Key</th><th>Joint</th>
<tr>
<td>z</td><td>HeadYaw</td>
</tr><tr>
<td>x</td><td>HeadPitch</td>
</tr><tr>
<td>q</td><td>LShoulderPitch</td>
</tr><tr>
<td>w</td><td>LShoulderRoll</td>
</tr><tr>
<td>e</td><td>LElbowYaw</td>
</tr><tr>
<td>r</td><td>LElbowRoll</td>
</tr><tr>
<td>t</td><td>LHipYawPitch</td>
</tr><tr>
<td>a</td><td>LHipRoll</td>
</tr><tr>
<td>s</td><td>LHipPitch</td>
</tr><tr>
<td>d</td><td>LKneePitch</td>
</tr><tr>
<td>f</td><td>LAnklePitch</td>
</tr><tr>
<td>g</td><td>LAnkleRoll</td>
</tr><tr>
<td>y</td><td>RHipYawPitch</td>
</tr><tr>
<td>u</td><td>RHipRoll</td>
</tr><tr>
<td>i</td><td>RHipPitch</td>
</tr><tr>
<td>o</td><td>RKneePitch</td>
</tr><tr>
<td>p</td><td>RAnklePitch</td>
</tr><tr>
<td>j</td><td>RAnkleRoll</td>
</tr><tr>
<td>k</td><td>RShoulderPitch</td>
</tr><tr>
<td>l</td><td>RShoulderRoll</td>
</tr><tr>
<td>n</td><td>RElbowYaw</td>
</tr><tr>
<td>m</td><td>RElbowRoll</td>
</tr>
</table>

## Testing Keyframes

**test_keyframe.lua** runs through the entire frame at real speed.  **test_keyframe2.lua** has the ability to run one frame at a time.  For both of these scripts, the syntax is:

> lua test\_keyframe.lua  _filename_

## File Format

All keframe motions we provide have the following naming convention: km_<Name>.lua (e.g. km_StandupFromFront.lua is the keyframe motion file for standing up from the robots front/stomach).

Keyframe motions are Lua tables with the following members:

    mot
      -- table name
    mot.servos
      -- list of motors/servos you want to control.
    mot.keyframes
      -- list of frames that the robot will go through
      stiffness (Only for NaoV3 and below)
        -- the motor stiffness/hardness for this frame
      angles
        -- the target motor positions for this frame
      duration
        -- the amount of time that it should take the robot to reach the target motor positions
## Example Keyframe File
The following was made in preparation for the 2013 Robocup Internationals. A NaoV4 head was swapped onto a NaoV3 body following a malfunction with the corresponding V4 body. As such, a V3 keyframe file was adapted to V4 and annotated nicely.

