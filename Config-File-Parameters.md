We use a configuration file to make changing between robots and location specific parameters easy. The configuration file loaded by the code is whatever file is named _Player/Config/Config.lua_. Normally we use a soft link to set the configuration file to one of the configurations we have.

For example, to set the config file to the Nao Webots one:
```
ln -s Config_Webots.lua Config.lua
```

The parameters are just table values contained in the Lua module.

### Split Config Files

As the project has grown in size so has the number of configuration parameters. Keeping all the parameters in one file can become unwieldy. We provide a method for splitting up the complete configuration between multiple files.

The _loadconfig_ function will load the parameters from another config file into the current one:
```lua
function loadconfig(configName)
  local localConfig=require(configName);
  for k,v in pairs(localConfig) do
    Config[k]=localConfig[k];
  end 
end

loadconfig('Config_Nao_World')
```

This is also beneficial for sharing sets of parameters between two different configurations without having to keep two copies. (_e.g._ the _Config_Nao_World.lua_ configuration is used by both the Webots Nao code and the actual Nao robot code)


# Parameters

<table border="0">

<tr><td colspan="2">High level overiew of the necessary configuration tables:</td></tr>
<tr><td>platform</td><td>
Name of the current running robot platform.
</td></tr>
<tr><td>dev</td><td>
Names of the platform dependent device interfaces.
</td></tr>
<tr><td>game</td><td>
Parameters relevant to the game including player id and team number.
</td></tr>
<tr><td>fsm</td><td>
Names of the finite state machines to use.
</td></tr>
<tr><td>camera</td><td>
Physical camera parameters including focal length, image size and camera settings.
</td></tr>
<tr><td>vision</td><td>
Parameters relevant to the Vision system.
</td></tr>
<tr><td>world</td><td>
Localization parameters and landmark positions.
</td></tr>
<tr><td>team</td><td>
Team coordination parameters.
</td></tr>
<tr><td>head</td><td>
Head parameters including camera positions and neck limits.
</td></tr>
<tr><td>km</td><td>
Names of keyframe files.
</td></tr>
<tr><td>sit</td><td>
Parameters relevant to the sit module.
</td></tr>
<tr><td>stance</td><td>
Parameters relevant to the stance module.
</td></tr>
<tr><td>kick</td><td>
Parameters relevant to the IK kick engine module.
</td></tr>
<tr><td>walk</td><td>
Parameters relevant to the ZMP walk engine module.
</td></tr>

</table>


The following sections provide a detailed description of the parameters in each table.


### camera

<table>

<tr><th>Name</th><th>Type</th><th>Description</th></tr>

<tr><td>ncamera</td><td>int</td><td>
Number of cameras on the robot.
</td></tr>
<tr><td>switchFreq</td><td>int</td><td>
Frequency to switch between the cameras in auto switch mode. Will switch every <i>switchFreq</i> images.
</td></tr>
<tr><td>width</td><td>int</td><td>
Width of the raw YUYV image in pixels.
</td></tr>
<tr><td>height</td><td>int</td><td>
Height of the raw YUYV image in pixels.
</td></tr>
<tr><td>x_center</td><td>int</td><td>
Horizontal center of the raw YUYV image in pixels.
</td></tr>
<tr><td>y_center</td><td>int</td><td>
Vertical center of the raw YUYV image in pixels.
</td></tr>
<tr><td>focal_length</td><td>int</td><td>
Focal length of the camera in pixels.
</td></tr>
<tr><td>focal_base</td><td>int</td><td>
Focal length of the camera in pixels.
</td></tr>
<tr><td>auto_param</td><td>array</td><td>
Array of camera parameter tables. These should be the parameters for any <i>auto</i> settings for the camera (auto exposure, auto gain, etc.). These parameters are set before those in the <i>param</i> array.
</td></tr>
<tr><td>param</td><td>array</td><td>
Array of camera parameter tables. The array should contain all other available parameters not specified in the <i>auto_param</i> array.These parameters are set after those in the <i>auto_param</i> array.
</td></tr>
<tr><td>lut_file</td><td>string</td><td>
Name of the look up table to use for color classification.
</td></tr>

</table>

### vision

<table>

<tr><th>Name</th><th>Type</th><th>Description</th></tr>

<tr><td>maxFPS</td><td>int</td><td>Maximum frame rate to allow the Vision algorithms to run at. Allows the user to throttle the vision process if it is taking up too much CPU.</td></tr>
<tr><td>scaleB</td><td>int</td><td>Size, in pixels, to scale the labeled image in the bit-or process.</td></tr>
<tr><td>ball_diameter</td><td>float</td><td>Diameter of the ball in meters.</td></tr>
<tr><td>ball_height_max</td><td>float</td><td>Maximum height we expect to detect the ball, in the robots Head frame.</td></tr>
<tr><td>check_for_ground</td><td>int</td><td>Flag to indicate that the ball detector should use the ground check.</td></tr>
<tr><td>yellow_goal_count_thres</td><td>int</td><td>Yellow pixel threshold to run the yellow goal detection. If there are less than this number of yellow pixels in the image the yellow goal detection is skipped.</td></tr>
<tr><td>enable_line_detection</td><td>int</td><td>Flag to indicate if the line detection should be run.</td></tr>
<tr><td>enable_spot_detection</td><td>int</td><td>Flag to indicate if the spot detection should be run.</td></tr>
<tr><td>enable_midfield_landmark_detection</td><td>int</td><td>Flag to indicate if the midfield landmark detection should be run. (used in the NSL)</td></tr>
<tr><td>copy_image_to_shm</td><td>int</td><td>Flag to enable copying the images to shared memory for debuggging.</td></tr>
<tr><td>store_all_images</td><td>int</td><td>Flag to indicate that all images should be copied to shared memory.</td></tr>
<tr><td>store_goal_detections</td><td>int</td><td>Flag to indicate that images where a goal was detected should be copied to shared memory.</td></tr>
<tr><td>store_ball_detections</td><td>int</td><td>Flag to indicate that images where a ball was detected should be copied to shared memory.</td></tr>
<tr><td>ballColor</td><td>int</td><td>The label color of the ball.</td></tr>
<tr><td>goal1Color</td><td>int</td><td>The label color of the first goal. (Should be consistent with the goal order in the <i>world</i> configuration)</td></tr>
<tr><td>goal2Color</td><td>int</td><td>The label color of the second goal. (Should be consistent with the goal order in the _world_ configuration)</td></tr>

</table>



## Locomotion ##
#### TODO: Config_Nao_Kick.lua
### Config_Nao_Walk.lua ###
    walk.tStep = .xx  
-- The tStep defines how long it will take for a robot to take its next step, in seconds 

    walk.bodyHeight = .xx  
-- The body height of the robot, in meters; changing this will alter how high the robot's natural stance is  

    walk.stepHeight = .0xx  
-- The height to which the robot raises its foot at each step. This parameter is very sensitive in terms of balance  

    walk.footY = .0xx  
-- The width of the robot's rest stance in meters  

    walk.supportX = 0.0xx  
-- The distance the ankles rest behind the torso, in meters  
  
    walk.supportY = 0.00x  
-- How far from the center of the foot the center of mass is placed during each step   
  
    walk.phSingle = {0.xx, 0.xx}  
--The ratio of double support time: single support time (standing on two feet vs. balancing on one foot)  
  
    walk.maxX = {-.0x, .0x};  
    walk.maxY = {-.0xx, .0xx};  
    walk.maxZ = {-.x, .x};  
--The max range of velocity for the robot in m/s, in x,y,z  
  
    walk.delay = X  
--The amount of seconds to delay walking after standing from fall  
  
--Parameters listed below are used in the gyro stabilization code  
--Parameters in the tables are {alpha, gyro gain, xxx, deadband}  
--Alpha alters how quickly the torque is applied in response to perturbation  
--Gain alters how much torque is applied in response to perturbation  
--xxx  
--Deadband defines the range of values that will not be considered as perturbation  

    walk.ankleImuParamX={0.15, -0.40*walk.gyroFactor, 1*math.pi/180, 5*math.pi/180};  
--This is used to apply torque in the X-direction from the ankles  

    walk.kneeImuParamX={0.1, -0.3*walk.gyroFactor, .5*math.pi/180, 5*math.pi/180};  
--This is used to apply torque in the X-direction from the knees  

    walk.ankleImuParamY={0.2, -2.7*walk.gyroFactor, .5*math.pi/180, 5*math.pi/180};  
--This is used to apply torque in the y-direction on the ankles  

    walk.hipImuParamY={0.1, -0.3*walk.gyroFactor, .5*math.pi/180, 5*math.pi/180};  
--This is used to apply torque in the y-direction on the hip   
  
    walk.imuOn = true;  
--Turn gyro-based stabilization on  
   
    walk.fsrOn = true;   
--Turn foot sensor-based stabilization on   
   
    walk.jointFeedbackOn = false;   
--Turn joint encoder-based feedback on    

## Localization
### Config_Nao_World.lua
#### TODO
--Localization parameters 

    world={};  
    world.n = 100;  
    world.xLineBoundary = 3.0;  
    world.yLineBoundary = 2.0;  
    world.xMax = 3.2;  
    world.yMax = 2.2;  
    world.goalWidth = 1.40;  
    world.ballYellow= {{3.0,0.0}};  
    world.ballCyan= {{-3.0,0.0}};  
    world.postYellow = {};  
    world.postYellow[1] = {3.0, 0.70};  
    world.postYellow[2] = {3.0, -0.70};  
    world.postCyan = {};  
    world.postCyan[1] = {-3.0, -0.70};  
    world.postCyan[2] = {-3.0, 0.70};  
    world.spot = {};  
    world.spot[1] = {-1.20, 0};  
    world.spot[2] = {1.20, 0};  
    world.landmarkCyan = {0.0, -2.4};  
    world.landmarkYellow = {0.0, 2.4};  
    world.cResample = 10; --Resampling interval  
    world.odomScale = {1.06, 1.06, 0.97};  

-- filter weights  

    world.rGoalFilter = 0.02;  
    world.aGoalFilter = 0.05;  
    world.rPostFilter = 0.02;  
    world.aPostFilter = 0.20;  