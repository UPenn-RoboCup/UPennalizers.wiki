Keyframes are ways to mapping and interpolating servo motor positions to create uniform robotic motion.  Our robot uses keyframes in its getup motions and, previously, in our kicks.

Keyframes are generated using the **gen_motion.lua** file in the Player folder and may be tested using the **test_keyframe.lua** or **test_keyframe2.lua** files.  (See below for syntax)

## Commands

* The **joint key commands** below will move the joints one way; using **SHIFT+command** will move it the other way.
* **+** increases the move resolution
* **-** decreases the move resolution
* **Space** toggles the hardness of the entire robot
* **1** toggles right leg hardness
* **2** toggles left leg hardness
* **3** toggles right arm hardness
* **4** toggles left arm hardness
* **h** help
* **Enter** saves the current joint angles
* **\\** removes the last recorded frame
* **Esc** generates the keyframe and exits


## Joint Names -> Joint Key Commands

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