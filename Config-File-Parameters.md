<table border="1">

<tr><th>Table Name</th><th>Key</th><th>Type</th><th>Description</th></tr>

<tr><td rowspan="1" valign="top">platform</td><td colspan="3" align="center">Name of the current running robot platform.</td></tr>


<tr><td rowspan="1" valign="top">dev</td><td colspan="3" style="text-align:center;">Names of the platform dependent device interfaces.</td></tr>
<tr><td rowspan="1" valign="top">game</td><td colspan="3" align="center">Parameters relevant to the game including player id and team number.</td></tr>

<tr><td rowspan="1" valign="top">fsm</td><td colspan="3" align="center">Names of the finite state machines to use.</td></tr>

<tr><td rowspan="12" valign="top">camera</td><td colspan="3" align="center">Physical camera parameters including focal length, image size and camera settings.</td></tr>
  <tr><td>ncamera</td><td>int</td><td>Number of cameras on the robot.</td></tr>
  <tr><td>switchFreq</td><td>int</td><td>Frequency to switch between the cameras in auto switch mode. Will switch every <i>switchFreq</i> images.</td></tr>
  <tr><td>width</td><td>int</td><td>Width of the raw YUYV image in pixels.</td></tr>
  <tr><td>height</td><td>int</td><td>Height of the raw YUYV image in pixels.</td></tr>
  <tr><td>x_center</td><td>int</td><td>Horizontal center of the raw YUYV image in pixels.</td></tr>
  <tr><td>y_center</td><td>int</td><td>Vertical center of the raw YUYV image in pixels.</td></tr>
  <tr><td>focal_length</td><td>int</td><td>Focal length of the camera in pixels.</td></tr>
  <tr><td>focal_base</td><td>int</td><td>Focal length of the camera in pixels.</td></tr>
  <tr><td>auto_param</td><td>array</td><td>Array of camera parameter tables. These should be the parameters for any <i>auto</i> settings for the camera (auto exposure, auto gain, etc.). These parameters are set before those in the <i>param</i> array.</td></tr>
  <tr><td>param</td><td>array</td><td>Array of camera parameter tables. The array should contain all other available parameters not specified in the <i>auto_param</i> array.These parameters are set after those in the <i>auto_param</i> array.</td></tr>
  <tr><td>lut_file</td><td>string</td><td>Name of the look up table to use for color classification.</td></tr>


<tr><td rowspan="1" valign="top">vision</td><td colspan="3" align="center">Parameters relevant to the Vision system.</td></tr>
<tr><td rowspan="1" valign="top">world</td><td colspan="3" align="center">Localization parameters and landmark positions.</td></tr>
<tr><td rowspan="1" valign="top">team</td><td colspan="3" align="center">Team coordination parameters.</td></tr>
<tr><td rowspan="1" valign="top">head</td><td colspan="3" align="center">Head parameters including camera positions and neck limits.</td></tr>
<tr><td rowspan="1" valign="top">km</td><td colspan="3" align="center">Names of keyframe files.</td></tr>
<tr><td rowspan="1" valign="top">sit</td><td colspan="3" align="center">Parameters relevant to the sit module.</td></tr>
<tr><td rowspan="1" valign="top">stance</td><td colspan="3" align="center">Parameters relevant to the stance module.</td></tr>
<tr><td rowspan="1" valign="top">kick</td><td colspan="3" align="center">Parameters relevant to the IK kick engine module.</td></tr>
<tr><td rowspan="1" valign="top">walk</td><td colspan="3" align="center">Parameters relevant to the ZMP walk engine module.</td></tr>

</table>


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

<table border="1">

<tr><th rowspan="2">Table</th><th colspan="3">Table Overview</th>
  <tr><th>Parameter Key</th><th>Type</th><th>Description</th></tr>

<tr><td rowspan="2" valign="top">platform</td><td colspan="3"><i>Name of the current running robot platform.</i></td></tr>
  <tr><td>name</td><td>string</td><td>Name of the robot platform. (e.g. 'nao', 'op', 'webots')</td></tr>

<tr><td rowspan="9" valign="top">dev</td><td colspan="3"><i>Names of the platform dependent device interfaces.</i></td></tr>
  <tr><td>body</td><td>string</td><td>Name of the platform dependent Body module.</td></tr>
  <tr><td>camera</td><td>string</td><td>Name of the platform dependent Camera module.</td></tr>
  <tr><td>kinematics</td><td>string</td><td>Name of the platform dependent Kinematics module.</td></tr>
  <tr><td>comm</td><td>string</td><td>Name of the platform dependent Comm module.</td></tr>
  <tr><td>monitor_comm</td><td>string</td><td>Name of the platform dependent MonitorComm module.</td></tr>
  <tr><td>game_control</td><td>string</td><td>Name of the platform dependent GameControl module.</td></tr>
  <tr><td>walk</td><td>string</td><td>Name of the platform dependent Walk module.</td></tr>
  <tr><td>kick</td><td>string</td><td>Name of the platform dependent Kick module.</td></tr>

<tr><td rowspan="6" valign="top">game</td><td colspan="3"><i>Parameters relevant to the game including player id and team number.</i></td></tr>
  <tr><td>teamNumber</td><td>int</td><td>Robot's team number.</td></tr>
  <tr><td>playerID</td><td>int</td><td>Robot's player ID. Used by team coordination.</td></tr>
  <tr><td>robotID</td><td>int</td><td>Robot's robot ID.</td></tr>
  <tr><td>teamColor</td><td>int</td><td>Default team color (1/0).</td></tr>
  <tr><td>nPlayers</td><td>int</td><td>Number of players on each team.</td></tr>

<tr><td rowspan="4" valign="top">fsm</td><td colspan="3"><i>Names of the finite state machines to use.</i></td></tr>
  <tr><td>game</td><td>string</td><td>Name of the GameFSM to run.</td></tr>
  <tr><td>body</td><td>array</td><td>Array of possible BodyFSM names to use.</td></tr>
  <tr><td>head</td><td>array</td><td>Array of possible HeadFSM names to use.</td></tr>

<tr><td rowspan="12" valign="top">camera</td><td colspan="3"><i>Physical camera parameters including focal length, image size and camera settings.</i></td></tr>
  <tr><td>ncamera</td><td>int</td><td>Number of cameras on the robot.</td></tr>
  <tr><td>switchFreq</td><td>int</td><td>Frequency to switch between the cameras in auto switch mode. Will switch every <i>switchFreq</i> images.</td></tr>
  <tr><td>width</td><td>int</td><td>Width of the raw YUYV image in pixels.</td></tr>
  <tr><td>height</td><td>int</td><td>Height of the raw YUYV image in pixels.</td></tr>
  <tr><td>x_center</td><td>int</td><td>Horizontal center of the raw YUYV image in pixels.</td></tr>
  <tr><td>y_center</td><td>int</td><td>Vertical center of the raw YUYV image in pixels.</td></tr>
  <tr><td>focal_length</td><td>int</td><td>Focal length of the camera in pixels.</td></tr>
  <tr><td>focal_base</td><td>int</td><td>Focal length of the camera in pixels.</td></tr>
  <tr><td>auto_param</td><td>array</td><td>Array of camera parameter tables. These should be the parameters for any <i>auto</i> settings for the camera (auto exposure, auto gain, etc.). These parameters are set before those in the <i>param</i> array.</td></tr>
  <tr><td>param</td><td>array</td><td>Array of camera parameter tables. The array should contain all other available parameters not specified in the <i>auto_param</i> array.These parameters are set after those in the <i>auto_param</i> array.</td></tr>
  <tr><td>lut_file</td><td>string</td><td>Name of the look up table to use for color classification.</td></tr>

<tr><td rowspan="17" valign="top">vision</td><td colspan="3"><i>Parameters relevant to the Vision system.</i></td></tr>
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

<tr><td rowspan="18" valign="top">world</td><td colspan="3"><i>Localization parameters and landmark positions.</i></td></tr>
  <tr><td>n</td><td>int</td><td>Number of particles to use in the particle filter.</td></tr>
  <tr><td>xLineBoundary</td><td>float</td><td>Distance to the x-axis boundary from the center.</td></tr>
  <tr><td>yLineBoundary</td><td>float</td><td>Distance to the y-axis boundary from the center.</td></tr>
  <tr><td>xMax</td><td>float</td><td>Maximum valid distance the robot can be along the x-axis, from the center.</td></tr>
  <tr><td>yMax</td><td>float</td><td>Maximum valid distance the robot can be along the y-axis, from the center.</td></tr>
  <tr><td>goalWidth</td><td>float</td><td>Width of the goal (post center to center).</td></tr>
  <tr><td>postYellow</td><td>array</td><td>TODO</td></tr>
  <tr><td>postCyan</td><td>array</td><td>TODO</td></tr>
  <tr><td>spot</td><td>array</td><td>TODO</td></tr>
  <tr><td>landmarkCyan</td><td>array</td><td>Position of the cyan landmark in the world.</td></tr>
  <tr><td>landmarkYellow</td><td>array</td><td>Position of the yellow landmark in the world.</td></tr>
  <tr><td>cResample</td><td>int</td><td>Interval to resample the particle filter.</td></tr>
  <tr><td>odomScale</td><td>array</td><td>Scaling factor of the odometry estimates. `{x, y, a}`</td></tr>
  <tr><td>rGoalFilter</td><td>float</td><td>Radius weight to use for goal detections in the particle filter.</td></tr>
  <tr><td>aGoalFilter</td><td>float</td><td>Angle weight to use for goal detections in the particle filter.</td></tr>
  <tr><td>rPostFilter</td><td>float</td><td>Radius weight to use for post detections in the particle filter.</td></tr>
  <tr><td>aPostFilter</td><td>float</td><td>Angle weight to use for post detections in the particle filter.</td></tr>

<tr><td rowspan="4" valign="top">team</td><td colspan="3"><i>Team coordination parameters.</i></td></tr>
  <tr><td>msgTimeout</td><td>float</td><td>Timeout to use for determining if we have lost communication with a robot.</td></tr>
  <tr><td>nonAttackerPenalty</td><td>float</td><td>Penalty, in seconds, to give to robots that are not the current attacker in determing roles.</td></tr>
  <tr><td>nonDefenderPenalty</td><td>float</td><td>Penalty, in meters, to give to robots that are not the current defender in determing roles.</td></tr>

<tr><td rowspan="11" valign="top">head</td><td colspan="3"><i>Head parameters including camera positions and neck limits.</i></td></tr>
  <tr><td>camOffsetZ<td>float</td><td>TODO</td></tr>
  <tr><td>pitchMin<td>float</td><td>Min pitch of the neck, in radians</td></tr>
  <tr><td>pitchMax<td>float</td><td>Max pitch of the neck, in radians</td></tr>
  <tr><td>yawMin<td>float</td><td>Min yaw of the neck, in radians</td></tr>
  <tr><td>yawMax<td>float</td><td>Max yaw of the neck, in radians</td></tr>
  <tr><td>cameraPos<td>array<sup>cam_pos</sup></td><td>TODO</td></tr>
  <tr><td>cameraAngle<td>array<sup>cam_angle</sup></td><td>TODO</td></tr>
  <tr><td>neckX<td>float</td><td>Distance from the robot center of mass to the neck joint along the robot x-axis.</td></tr>
  <tr><td>neckZ<td>float</td><td>Distance from the robot center of mass to the neck joint along the robot z-axis.</td></tr>
  <tr><td>bodyTilt<td>float</td><td>Normal tilt of the robot while standing, in radians.</td></tr>

<tr><td rowspan="5" valign="top">km</td><td colspan="3"><i>Names of keyframe files.</i></td></tr>
  <tr><td>kick_right</td><td>string</td><td>Filename of the right kick keyframe.</td></tr>
  <tr><td>kick_left</td><td>string</td><td>Filename of the left kick keyframe.</td></tr>
  <tr><td>standup_front</td><td>string</td><td>Filename of the standup from front keyframe.</td></tr>
  <tr><td>standup_back</td><td>string</td><td>Filename of the standup from back keyframe.</td></tr>

<tr><td rowspan="4" valign="top">sit</td><td colspan="3"><i>Parameters relevant to the sit module.</i></td></tr>
  <tr><td>bodyHeight</td><td>float</td><td>Target body height for the robot to sit to, in meters.</td></tr>
  <tr><td>supportX</td><td>float</td><td>TODO</td></tr>
  <tr><td>dpLimit</td><td>array</td><td>TODO</td></tr>

<tr><td rowspan="3" valign="top">stance</td><td colspan="3"><i>Parameters relevant to the stance module.</i></td></tr>
  <tr><td>dpLimit</td><td>array</td><td>TODO</td></tr>
  <tr><td>delay</td><td>float</td><td>Amount of time, in seconds, to stand still after standing to regain balance.</td></tr>

<tr><td rowspan="1" valign="top">kick</td><td colspan="3"><i>Parameters relevant to the IK kick engine module.</i></td></tr>

<tr><td rowspan="19" valign="top">walk</td><td colspan="3"><i>Parameters relevant to the ZMP walk engine module.</i></td></tr>
  <tr><td>tStep</td><td>float</td><td>The tStep defines how long it will take for a robot to take its next step, in seconds.</td></tr>
  <tr><td>bodyHeight</td><td>float</td><td>The body height of the robot, in meters; changing this will alter how high the robot's natural stance is.</td></tr>
  <tr><td>stepHeight</td><td>float</td><td>The height to which the robot raises its foot at each step. This parameter is very sensitive in terms of balance.</td></tr>
  <tr><td>footY</td><td>float</td><td>The width of the robot's rest stance in meters.</td></tr>
  <tr><td>supportX</td><td>float</td><td>The distance the ankles rest behind the torso, in meters.</td></tr>
  <tr><td>supportY</td><td>float</td><td>How far from the center of the foot the center of mass is placed during each step.</td></tr>
  <tr><td>phSingle</td><td>array</td><td>The ratio of double support time: single support time (standing on two feet vs. balancing on one foot).</td></tr>
  <tr><td>maxX</td><td>array</td><td>{min, max} walk velocity (m/s) in the x-axis of the robot, in the robot frame.</td></tr>
  <tr><td>maxY</td><td>array</td><td>{min, max} walk velocity (m/s) in the y-axis of the robot, in the robot frame.</td></tr>
  <tr><td>maxZ</td><td>array</td><td>{min, max} walk velocity (m/s) in the z-axis of the robot, in the robot frame.</td></tr>
  <tr><td>delay</td><td>float</td><td>The amount of seconds to delay walking after standing from fall.</td></tr>
  <tr><td>ankleImuParamX</td><td>array<sup>gyro_stab</sup></td><td>This is used to apply torque in the X-direction from the ankles.</td></tr>
  <tr><td>kneeImuParamX</td><td>array<sup>gyro_stab</sup></td><td>This is used to apply torque in the X-direction from the knees.</td></tr>
  <tr><td>ankleImuParamY</td><td>array<sup>gyro_stab</sup></td><td>This is used to apply torque in the y-direction on the ankles.</td></tr> 
  <tr><td>hipImuParamY</td><td>array<sup>gyro_stab</sup></td><td>This is used to apply torque in the y-direction on the hip.</td></tr> 
  <tr><td>imuOn</td><td>bool</td><td>Flag to enable/disable the gyro based stabilization.</td></tr>
  <tr><td>fsrOn</td><td>bool</td><td>Flag to enable/disable the foot sensor based stabilization.</td></tr>
  <tr><td>jointFeedbackOn</td><td>bool</td><td>Flag to enable/disable the joint encoder based feedback.</td></tr>


</table>

<!-- gyro_stab format
--Parameters listed below are used in the gyro stabilization code  
--Parameters in the tables are {alpha, gyro gain, xxx, deadband}  
--Alpha alters how quickly the torque is applied in response to perturbation  
--Gain alters how much torque is applied in response to perturbation  
--xxx  
--Deadband defines the range of values that will not be considered as perturbation  
-->
