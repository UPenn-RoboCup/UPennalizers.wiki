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



