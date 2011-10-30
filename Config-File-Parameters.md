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
<tr><td><b>platform</b></td><td>
Name of the current running robot platform.
</td></tr>
<tr><td><b>dev</b></td><td>
Names of the platform dependent device interfaces.
</td></tr>
<tr><td><b>game</b></td><td>
Parameters relevant to the game including player id and team number.
</td></tr>
<tr><td><b>fsm</b></td><td>
Names of the finite state machines to use.
</td></tr>
<tr><td><b>camera</b></td><td>
Physical camera parameters including focal length, image size and camera settings.
</td></tr>
<tr><td><b>vision</b></td><td>
Parameters relevant to the Vision system.
</td></tr>
<tr><td><b>world</b></td><td>
Localization parameters and landmark positions.
</td></tr>
<tr><td><b>team</b></td><td>
Team coordination parameters.
</td></tr>
<tr><td><b>head</b></td><td>
Head parameters including camera positions and neck limits.
</td></tr>
<tr><td><b>km</b></td><td>
Names of keyframe files.
</td></tr>
<tr><td><b>sit</b></td><td>
Parameters relevant to the sit module.
</td></tr>
<tr><td><b>stance</b></td><td>
Parameters relevant to the stance module.
</td></tr>
<tr><td><b>kick</b></td><td>
Parameters relevant to the IK kick engine module.
</td></tr>
<tr><td><b>walk</b></td><td>
Parameters relevant to the ZMP walk engine module.
</td></tr>

</table>


The following sections provide a detailed description of the parameters in each table.




## Under Construction ##
The config file parameters are explained below. They are similar for OP.   

### Config_Nao.lua
TODO

## Vision ##
### Config_Nao_Camera.lua
    camera = {};
    camera.ncamera = 2;
    camera.switchFreq = 5;
    camera.width = 320;
    camera.height = 240;
    camera.x_center = 160;
    camera.y_center = 120;

    camera.focal_length = 383; -- in pixels
    camera.focal_base = 320; -- image width used in focal length calculation

    camera.auto_param = {};
    camera.auto_param[1] = {key='auto_exposure',      val={0, 0}};
    camera.auto_param[2] = {key='auto_white_balance', val={0, 0}};
    camera.auto_param[3] = {key='autogain',           val={0, 0}};

The camera parameters (each a values from 0-255) for each camera.  

    camera.param = {};
    camera.param[1] = {key='exposure',      val={150, 150}};
    camera.param[2] = {key='gain',          val={113, 113}};
    camera.param[3] = {key='brightness',    val={89, 89}};
    camera.param[4] = {key='contrast',      val={64, 64}};
    camera.param[5] = {key='saturation',    val={215, 215}};
    camera.param[6] = {key='red_balance',   val={67, 67}};
    camera.param[7] = {key='blue_balance',  val={160, 160}};
    camera.param[8] = {key='hue',           val={0, 0}};

The name of the look-up-table is passed here. The lut must be in */Player/Data/* 
 
    camera.lut_file = 'lut_grasp_green_lines.raw';

### Config_Nao_Vision.lua ###

    color = {};  
-- determines which binary digit signifies each of the colors used

    vision.maxFPS = 30;  
-- Max number of frames that will be processed in a second.  

    vision.scaleB = 4;  
-- scale factor for shrinking label A into label B

    vision.ball_diameter = 0.065;  
-- diameter of ball

    vision.ball_height_max = -0.20;  
-- maximum height in world coordinates (in z direction) that we assume a ball will go - no robots kick the ball in the air, so this is low

    vision.yellow_goal_count_thres = 150;  
-- check for a yellow goal if there is at least this many yellow pixels? *Check this*


    vision.enable 
turns on and off many of the detection algorithms, so certain expensive processes can be turned off

    vision.enable_line_detection  
-- binary: enables line detection

    vision.enable_spot_detection  
-- binary: enables spot detection

    vision.enable_midfield_landmark_detection  
-- binary: enables landmark detection (this is always 0 for SPL)

    vision.enable_velocity_detection  
-- binary: enables velocity filter (always 0: Velocity is not implemented in this version of the code)


    vision.copy_image_to_shm = 1;  
-- use this to enable copying images to shm (for colortables, testing)

    vision.store_all_images = 1;  
-- use this to enable storing all images

    vision.store_goal_detections = 0;  
-- use this to enable storing images where the goal was detected

    vision.store_ball_detections = 0;  
-- use this to enable storing images where the ball was detected
 
    vision.check_for_ground = 1;  
-- use this to enable ground check


    vision.use_point_goal = 0;  
-- use this to substitute goal check with blue/yellow ball check

    vision.ballColor = color.orange;
    vision.goal1Color = color.yellow;
    vision.goal2Color = color.cyan;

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