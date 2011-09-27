## Under Construction ##

## Vision ##

color = {}; -- determines which binary digit signifies each of the colors used

vision.maxFPS = 30; -- Max number of frames that will be processed in a second.  
vision.scaleB = 4; -- scale factor for shrinking label A into label B
vision.ball_diameter = 0.065; -- diameter of ball
vision.ball_height_max = -0.20; -- maximum height in world coordinates (in z direction) that we assume a ball will go - no robots kick the ball in the air, so this is low
vision.yellow_goal_count_thres = 150; -- check for a yellow goal if there is at least this many yellow pixels? *Check this*

vision.enable turns on and off many of the detection algorithms, so certain expensive processes can be turned off
vision.enable_line_detection -- binary: enables line detection
vision.enable_spot_detection -- binary: enables spot detection
vision.enable_midfield_landmark_detection -- binary: enables landmark detection (this is always 0 for SPL)
vision.enable_velocity_detection -- binary: enables velocity filter (always 0: Velocity is not implemented in this version of the code)
-- use this to enable copying images to shm (for colortables, testing)
vision.copy_image_to_shm = 1;
-- use this to enable storing all images
vision.store_all_images = 1;
-- use this to enable storing images where the goal was detected
vision.store_goal_detections = 0;
-- use this to enable storing images where the ball was detected
vision.store_ball_detections = 0;
-- use this to enable ground check 
vision.check_for_ground = 1;

-- use this to substitute goal check with blue/yellow ball check
vision.use_point_goal = 0;

vision.ballColor = color.orange;
vision.goal1Color = color.yellow;
vision.goal2Color = color.cyan;
