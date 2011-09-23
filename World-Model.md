## Poses

The state of every object in the world is represented by its 2D pose:

    pose:
      x: x-axis coordinate [m]
      y: y-axis coordinate [m]
      a: orientation angle [rad]

    vector form: {x, y, a}


**NOTE:** All calculations are done using the right hand rule.

## Frames

There are two important frames in the system, the world frame and robot frame.

The world frame is the global frame and is fixed to the center of the field. The positive x-axis points towards the yellow goal as shown below.

![Field](https://fling.seas.upenn.edu/~robocup/files/figures/field_robot_example.png)

There is also a robot frame attached to each robot. These frames are defined such that the origin is at the center of the robot with the x-axis forward and the y-axis to the left.

## Transforming Data

There are two functions in util.lua that can be used to transform poses between frames.

**util.pose_global(pRelative, pose)** - transform the pose _pose_ in the _pRelative_ frame to the global frame

**util.pose_relative(pGlobal, pose)** - transform the pose _pGlobal_ into the frame defined by _pose_

both of these functions use the vector form of a pose `{x, y, a}`

## Example Usage

The following are some example cases of how to transform data from one frame to another. All the values in the example are taken at the same time as the figure of the field above.

### Ball

Each robot calculates the position of the ball in its local robot frame. The current ball location is stored in shared memory.

First, get the ball location:
`
> ball = wcm.get_ball_xy();
> util.ptable(ball);
1	0.91375672453896
2	-0.025673485446293
`

**NOTE:** the ball is symmetric so its orientation is not defined. Here we are just using an angle of 0.
