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

_NOTE:_ any parameter types that have a superscript (e.g. array<sup>special</sup> ) are tables or arrays that have a special format. You can find a description of these formats in the next section.
<table border="1">

<tr><th rowspan="2">Table</th><th colspan="3">Table Overview</th>
  <tr><th>Parameter Key</th><th>Type</th><th>Description</th></tr>

<tr><td rowspan="2" valign="top">platform</td><td colspan="3"><i>Name of the current running robot platform.</i></td></tr>
  <tr><td>name</td><td>string</td><td>Name of the robot platform. (e.g. 'nao', 'op', 'webots')</td></tr>

<tr><td rowspan="9" valign="top">dev</td><td colspan="3"><i>Names of the platform dependent device interfaces.</i></td></tr>
  <tr><td>body</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/Body.html">Body</a> module.</td></tr>
  <tr><td>camera</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/Camera.html">Camera</a> module.</td></tr>
  <tr><td>kinematics</td><td>string</td><td>Name of the platform dependent Kinematics module.</td></tr>
  <tr><td>comm</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/Comm.html">Comm</a> module.</td></tr>
  <tr><td>monitor_comm</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/Comm.html">MonitorComm</a> module.</td></tr>
  <tr><td>game_control</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/GameControl.html">GameControl</a> module.</td></tr>
  <tr><td>walk</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/walk.html">walk</a> module.</td></tr>
  <tr><td>kick</td><td>string</td><td>Name of the platform dependent <a href="http://www.seas.upenn.edu/~robocup/files/docs/modules/kick.html">kick</a> module.</td></tr>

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
  <tr><td>focal_base</td><td>int</td><td>Width, in pixels, of the image size used in the focal length calculation..</td></tr>
  <tr><td>auto_param</td><td>table<sup>cam_param</sup></td><td>Array of camera parameter tables. These should be the parameters for any <i>auto</i> settings for the camera (auto exposure, auto gain, etc.). These parameters are set before those in the <i>param</i> array.</td></tr>
  <tr><td>param</td><td>table<sup>cam_param</sup></td><td>Array of camera parameter tables. The array should contain all other available parameters not specified in the <i>auto_param</i> array.These parameters are set after those in the <i>auto_param</i> array.</td></tr>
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
  <tr><td>postYellow</td><td>array</td><td>Position of each yellow post in the world</td></tr>
  <tr><td>postCyan</td><td>array</td><td>Position of each cyan post in the world</td></tr>
  <tr><td>spot</td><td>array</td><td>Position of each spot in the world</td></tr>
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
  <tr><td>camOffsetZ<td>float</td><td><b>TODO</b></td></tr>
  <tr><td>pitchMin<td>float</td><td>Min pitch of the neck, in radians</td></tr>
  <tr><td>pitchMax<td>float</td><td>Max pitch of the neck, in radians</td></tr>
  <tr><td>yawMin<td>float</td><td>Min yaw of the neck, in radians</td></tr>
  <tr><td>yawMax<td>float</td><td>Max yaw of the neck, in radians</td></tr>
  <tr><td>cameraPos<td>array<sup>cam_pos</sup></td><td><b>TODO</b></td></tr>
  <tr><td>cameraAngle<td>array<sup>cam_angle</sup></td><td><b>TODO</b></td></tr>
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
  <tr><td>supportX</td><td>float</td><td>The distance the ankles rest behind the torso, in meters.</td></tr>
  <tr><td>dpLimit</td><td>array</td><td>The max speed at which the torso can move in meters/second.</td></tr>

<tr><td rowspan="3" valign="top">stance</td><td colspan="3"><i>Parameters relevant to the stance module.</i></td></tr>
  <tr><td>dpLimit</td><td>array</td><td>The max speed at which the torso can move in meters/second.</td></tr>
  <tr><td>delay</td><td>float</td><td>Amount of time, in milliseconds, to stand still after standing to regain balance.</td></tr>

<tr><td rowspan="20" valign="top">kick</td><td colspan="3"><i>Parameters relevant to the IK kick engine module.</i></td></tr>
  <tr><td>tSensorDelay</td><td>float</td><td>The delay between sending an actuator command and sensing the movement.</td></tr>
  <tr><td>torsoSensorParamX</td><td>array</td><td>The gain for join encoder feedback in the x direction.</td></tr>
  <tr><td>torsoSensorParamY</td><td>array</td><td>The gain for join encoder feedback in the y direction.</td></tr>
  <tr><td>gyroFactor</td><td>float</td><td>Ratio to normalize gyro gains into units of degree/second</td></tr>
  <tr><td>ankleImuParamX</td><td>array</td><td>This is used to apply torque in the X-direction from the ankles.</td></tr>
  <tr><td>kneeImuParamX</td><td>array</td><td>This is used to apply torque in the X-direction from the knees.</td></tr>
  <tr><td>ankleImuParamY</td><td>array</td><td>This is used to apply torque in the y-direction on the ankles.</td></tr>
  <tr><td>hipImuParamY</td><td>array</td><td>This is used to apply torque in the y-direction on the hip.</td></tr>
  <tr><td>armImuParamX</td><td>array</td><td>Gain in x direction for using arms to stabilize.</td></tr>
  <tr><td>armImuParamY</td><td>array</td><td>Gain in y direction for using arms to stabilize.</td></tr>
  <tr><td>qLArm</td><td>array</td><td>Kick arm pose for left arm</td></tr>
  <tr><td>qRArm</td><td>array</td><td>Kick arm pose for right arm</td></tr>
  <tr><td>armGain</td><td>float</td><td>Controls amount of arm swinging during kick.  Smaller value = larger swing.</td></tr>
  <tr><td>supportCompL</td><td>array</td><td>Change in (x,y,z) coordinates of left foot from calculated position for better stabilization during kick.</td></tr>
  <tr><td>supportCompR</td><td>array</td><td>Change in (x,y,z) coordinates of right foot from calculated position for better stabilization during kick.</td></tr>
  <tr><td>kickLeft</td><td>array</td><td>Kick states for left-forward kick.</td></tr>
  <tr><td>kickRight</td><td>array</td><td>Kick states for right-forward kick.</td></tr>
  <tr><td>kickSideLeft</td><td>array</td><td>Kick states for left-side kick.</td></tr>
  <tr><td>kickSideRight</td><td>array</td><td>Kick states for right-side kick.</td></tr>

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


### Special Parameter Formats

<table border="1">

<tr><th>Param Type</th><th colspan="3">Decription</th>

<tr><td>table<sup>cam_param</sup></td><td>
A <i>cam_param</i> table is an array of tables that have two entries: <i>key</i> and <i>val</i>. Where <i>key</i> is the string name of the camera parameter and <i>val</i> is the value to set. The following is a simple example of a <i>cam_param</i> table to set the camera brightness and gain:<br>
<code class="blockcode">cam_param = {{key='brightness', val=100}, {key='gain', val=64}};</code>
</td></tr>

<tr><td>array<sup>cam_pos</sup></td><td>
The <i>cam_pos</i> parameter is an array of position vectors, <code class="inlinecode">{x, y, z}</code>, indicating the position of the camera.
</td></tr>

<tr><td>array<sup>cam_angle</sup></td><td>
The <i>cam_angle</i> parameter is an array of Euler angles, <code class="inlinecode">{x, y, z}</code>, indicating the rotation of the camera.
</td></tr>


<tr><td>array<sup>gyro_stab</sup></td><td>
The <i>gyro_stab</i>, gyro stability, parameter format is an array with the following format: <code class="inlinecode">{alpha, gain, xxx, deadband}</code>
<ul type="none">
<li>alpha - Alters how quickly the torque is applied in response to perturbation. 
<li>gain - Alters how much torque is applied in response to perturbation.
<li>xxx - TODO
<li>deadband - Defines the range of values that will not be considered as perturbation.
</ul>
</td></tr>

</table>



## Example

The following is an example of a complete Config file:

```lua
module(..., package.seeall);

require('vector')
require('parse_hostname')


-- Color Label Indexes
color = {};
color.orange = 1;
color.yellow = 2;
color.cyan = 4;
color.field = 8;
color.white = 16;


-- Platform Parameters
platform = {};
platform.name = 'nao'


-- Devive Interface Libraries
dev = {};
dev.body = 'NaoBody'; 
dev.camera = 'NaoCam';
dev.kinematics = 'NaoKinematics';
dev.comm = 'NaoComm';
dev.monitor_comm = 'NaoMonitorComm';
dev.game_control = 'NaoGameControl';
dev.walk = 'NaoWalk';
dev.kick = 'NaoKick';


-- Game Parameters
game = {};
game.teamNumber = 26;
game.playerID = parse_hostname.get_player_id();
game.robotID = game.playerID;
game.teamColor = parse_hostname.get_team_color();
game.nPlayers = 4;


-- FSM Parameters
fsm = {};
fsm.game = 'RoboCup';
if (game.playerID == 1) then
  fsm.body = {'NaoGoalie'};
  fsm.head = {'NaoGoalie'};
else
  fsm.body = {'NaoDribble'};
  fsm.head = {'NaoPlayer'};
end


-- Team Parameters
team = {};
team.msgTimeout = 5.0;
team.nonAttackerPenalty = 6.0;
team.nonDefenderPenalty = 0.5;


--Head Parameters
head = {};
head.camOffsetZ = 0.41;
head.pitchMin = -35*math.pi/180;
head.pitchMax = 30*math.pi/180;
head.yawMin = -120*math.pi/180;
head.yawMax = 120*math.pi/180;
head.cameraPos = {{0.05390, 0.0, 0.06790},
                  {0.04880, 0.0, 0.02381}}; 
head.cameraAngle = {{0.0, 0.0, 0.0},
                    {0.0, 40*math.pi/180, 0.0}};
head.neckZ = 0.14;
head.neckX = 0;  
head.bodyTilt = 0;


-- Keyframe Files
km = {};
km.kick_right = 'km_Nao_KickForwardRight.lua';
km.kick_left = 'km_Nao_KickForwardLeft.lua';
km.standup_front = 'km_Nao_StandupFromFrontFaster.lua';
km.standup_back = 'km_Nao_StandupFromBackFasterNew.lua';


-- Sitting Parameters
sit = {};
sit.bodyHeight = 0.22;
sit.supportX = 0;
sit.dpLimit = vector.new({.1,.01,.03,.1,.3,.1});


-- Standing Parameters
stance = {};
stance.dpLimit = vector.new({.04, .03, .04, .05, .4, .1});
stance.delay = 80;


-- Camera Parameters
camera = {};
camera.ncamera = 2;
camera.switchFreq = 5;
camera.width = 320;
camera.height = 240;
camera.x_center = 160;
camera.y_center = 120;
camera.focal_length = 383;
camera.focal_base = 320;
camera.auto_param = {};
camera.auto_param[1] = {key='auto_exposure',      val={0, 0}};
camera.auto_param[2] = {key='auto_white_balance', val={0, 0}};
camera.auto_param[3] = {key='autogain',           val={0, 0}};
camera.param = {};
camera.param[1] = {key='exposure',      val={150, 150}};
camera.param[2] = {key='gain',          val={113, 113}};
camera.param[3] = {key='brightness',    val={89, 89}};
camera.param[4] = {key='contrast',      val={64, 64}};
camera.param[5] = {key='saturation',    val={215, 215}};
camera.param[6] = {key='red_balance',   val={67, 67}};
camera.param[7] = {key='blue_balance',  val={160, 160}};
camera.param[8] = {key='hue',           val={0, 0}};
camera.lut_file = 'lut_grasp_green_lines.raw';


-- Vision Parameters
vision = {};
vision.maxFPS = 30;
vision.scaleB = 4;
vision.ball_diameter = 0.065;
vision.ball_height_max = -0.20;
vision.yellow_goal_count_thres = 150;
vision.enable_line_detection = 1;
vision.enable_spot_detection = 0;
vision.enable_midfield_landmark_detection = 0;
vision.enable_velocity_detection = 0;
vision.copy_image_to_shm = 1;
vision.store_all_images = 1;
vision.store_goal_detections = 0;
vision.store_ball_detections = 0;
vision.check_for_ground = 1;
vision.use_point_goal = 0;
vision.ballColor = color.orange;
vision.goal1Color = color.yellow;
vision.goal2Color = color.cyan;


-- World Parameters 
world = {};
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
world.cResample = 10;
world.odomScale = {1.06, 1.0, 0.97};
world.rGoalFilter = 0.02;
world.aGoalFilter = 0.05;
world.rPostFilter = 0.02;
world.aPostFilter = 0.20;


-- Walk Parameters
walk = {};
walk.tStep = 0.45;
walk.tZmp = 0.17;
walk.bodyHeight = 0.31;
walk.stepHeight = 0.018;
walk.footY = 0.0475;
walk.supportX = 0.020;
walk.supportY = 0.003;
walk.hipPitchCompensation = 0;
walk.anklePitchCompensation = -3*math.pi/180;
walk.anklePitchComp = {0, 0};
walk.tSensorDelay = 0.035;
walk.torsoSensorGainX = 0.0;
walk.torsoSensorGainY = 0.01;
walk.phSingle = {0.16, 0.84};
walk.maxX = {-.06, .06};
walk.maxY = {-.045, .045};
walk.maxZ = {-.3, .3};
walk.fsr_threshold = 0.3;
walk.tDelayBalance = .6;
walk.gyroFactor = 0.001;
walk.ankleImuParamX = {0.15, -0.40*walk.gyroFactor, 1*math.pi/180, 5*math.pi/180};
walk.kneeImuParamX = {0.1, -0.3*walk.gyroFactor, .5*math.pi/180, 5*math.pi/180};
walk.ankleImuParamY = {0.10, -2.5*walk.gyroFactor, .5*math.pi/180, 5*math.pi/180};
walk.hipImuParamY = {0.1, -0.3*walk.gyroFactor, .5*math.pi/180, 5*math.pi/180};
walk.delay = 2;
walk.imuOn = true;
walk.fsrOn = true;
walk.jointFeedbackOn = false;
walk.qLArm = math.pi/180*vector.new({105, 12, -85, -30});
walk.qRArm = math.pi/180*vector.new({105, -12, 85, 30});


-- Kick Parameters
kick={}
kick.tSensorDelay = 0.10;
kick.torsoSensorParamX = {1-math.exp(-.010/0.2), 0} 
kick.torsoSensorParamY = {1-math.exp(-.010/0.2), 0}
gyroFactor = 0.001;
kick.ankleImuParamX = {0.1, -0.3*gyroFactor, 1*math.pi/180, 5*math.pi/180};
kick.kneeImuParamX  = {0.1, -0.4*gyroFactor, .5*math.pi/180, 5*math.pi/180};
kick.ankleImuParamY = {0.1, -0.7*gyroFactor, .5*math.pi/180, 5*math.pi/180};
kick.hipImuParamY   = {0.1, -0.3*gyroFactor, .5*math.pi/180, 5*math.pi/180};
kick.armImuParamX   = {0.0, -10*gyroFactor, 20*math.pi/180, 45*math.pi/180};
kick.armImuParamY   = {0.0, -10*gyroFactor, 20*math.pi/180, 45*math.pi/180};
kick.qLArm = math.pi/180*vector.new({105, 20, -85, -30});
kick.qRArm = math.pi/180*vector.new({105, -20, 85, 30});
kick.armGain = 0.20;
kick.supportCompL = vector.new({0, 0, 0}); 
kick.supportCompR = vector.new({0, 0, 0} ); 
kick.kickLeft = { {1, 0.6, {0,0,0}}, --Stabilize
                  {1, 0.6, {0,-0.06,0}}, --COM slide
                  {2, 0.3, {0,-0.06,0}, {-0.07,-0.03,0}, 0.07, 20*math.pi/180}, --Lifting
                  {4, 0.3, {0,-0.06,0}, {0.20,0,0}, 0.04, -10*math.pi/180}, --Kicking
                  {2, 0.6, {0,-0.06,0}, {-0.13,0.03,0}, 0, 0}, --Landing
                  {1, 0.6, {0.00,-0.0, 0}}, --COM slide
                  {1, 0.6, {0.00,-0.0, 0}}} --Stabilize
kick.kickRight = {{1, 0.6, {0,0,0}}, --Stabilize
                  {1, 0.6, {0,0.060,0}}, --COM slide
                  {3, 0.3, {0,0.060,0}, {-0.07,0.03,0}, 0.07, 20*math.pi/180}, --Lifting
                  {5, 0.3, {0,0.060,0}, {0.20,0,0},  0.04, -10*math.pi/180}, --Kicking
                  {3, 0.6, {0,0.060,0}, {-0.13,-0.03,0}, 0, 0}, --Landing
                  {1, 0.6, {0.00, 0.0, 0}}, --COM slide
                  {1, 0.6, {0.00, 0.0, 0}}} --Stabilize
kick.kickSideLeft = { {1, 1, {0,0,0}}, --Stabilize
                      {1, 0.6, {0,-0.06,0}}, --COM slide
                      {2, 0.6, {0,-0.06,0}, {-0.07,-0.03,0}, 0.07, 20*math.pi/180}, --Lifting
                      {4, 0.3, {0,-0.06,0}, {0.20,0,0},  0.04, -10*math.pi/180}, --Kicking
                      {2, 0.6, {0,-0.06,0}, {-0.07,0.030,0}, 0, 0}, --Landing
                      {1, 0.6, {0.03,0, 0}}, --COM slide
                      {1, 0.6, {0.03,0, 0}}} --Stabilize
kick.kickSideRight = {{1, 1, {0,0,0}}, --Stabilize
                      {1, 0.6, {0,0.060,0}}, --COM slide
                      {3, 0.6, {0,0.060,0}, {-0.07,0.03,0}, 0.07, 20*math.pi/180}, --Lifting
                      {5, 0.3, {0,0.060,0}, {0.20,0,0},  0.04, -10*math.pi/180}, --Kicking
                      {3, 0.6, {0,0.060,0}, {-0.07,-0.030,0}, 0, 0}, --Landing
                      {1, 0.6, {0.03, 0, 0}}, --COM slide
                      {1, 0.6, {0.03, 0, 0}}} --Stabilize
```