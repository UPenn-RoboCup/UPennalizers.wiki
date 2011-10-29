## Role Assignment

The team strategy implemented on the robots uses a role based system. At any point in time each robot is assigned a unique role based on the combined state of all three robots. There are three distinct roles that the robots can be assigned to:

* Attacker - Assigned to chase after the ball.
* Defender - Assigned to get between the ball and the defending goal. 
* Supporter - Assigned to position near the attacking goal.

Each robot stores the most current state received from the other team members. The robot then uses the data from these states to determine its current role. Each robot determines its own role using a common strategy. In this way it is completely decentralized and will work when there is lossy communication or robot hardware failures. 

The roles have different priorities. The attacker has the highest priority, followed by the defender and supporter respectively. Each robot defaults to the attacker and in the event of no communication between the robots each robot would assign itself the role of attacker.

The heuristic used to determine the attacker is the estimated time of arrival (_ETA_) to the ball. The robots share the relative ball position and the time it was last seen. The _ETA_ is then determined by the distance to the ball with a penalty for the time since the robot has seen the ball scaled by a constant, _&gamma;_. The value for _&gamma;_ was determined experimentally. The robot with the minimum _ETA_ is then assigned the attacker.

<p align="center"><i>ETA(x, y, t) = &radic;(x^2 + y^2) + &gamma; * t<i></p>

The heuristic that is used to determine the defender is the distance to the defending goal. The defender is chosen from the remaining players after the attacker is assigned. The robots share their current pose in the world frame and this is used to decide the defender. The remaining robot is assigned the role of supporter.

The implementation also includes hysteresis to avoid unwanted oscillations between the roles. The hysteresis is added into the ball _ETA_ and distance to the defending goal. A robot that is not currently the attacker or defender has their _ETA_ and distance to the defending goal increased respectively. 

## Policies

The policies followed by each role are determined from potential field that are dynamically generated based on the current game state. The values in the potential fields represent the desired walk velocity of the robot. The policies for each role are a combination of point based attraction and repulsion fields. Let _(x, y)_ denote the robot position, _(x<sub>i</sub> , y<sub>i</sub> )_ denote a position of interest and _s_ the extent of the attraction. 

<p align="center"><i>d = &radic;((x<sub>i</sub> - x)^2 + (y<sub>i</sub> - y)^2)<br>
&theta; = arctan(y<sub>i</sub> - y)/(x<sub>i</sub> - x))</i></p>

Then an attraction field, _A(x<sub>i</sub> , y<sub>i</sub> )_ is determined as follows:

<p align="center"><i>
&Delta;x = max(-s, min(d, s)) * cos(&theta;)<br>
&Delta;y = max(-s, min(d, s)) * \sin(&theta;)<br>
A(x<sub>i</sub> , y<sub>i</sub> ) = (&Delta;x, &Delta;y)
</i></p>

And a repulsion field:

<p align="center"><i>
&Delta;x = -1 * max((s - d), 0) * cos(&theta;)<br>
&Delta;y = -1 * max((s - d), 0) * sin(&theta;)<br>
R(x<sub>i</sub> , y<sub>i</sub> ) = (&Delta;x, &Delta;y)
</i></p>

The most important thing in RoboCup is to know the location of the ball. For this reason we define the orientation of each robot, independent of the role, to always have the body facing the ball.

The attacker has the most important job which is to get to and control the ball. Therefore the potential field for the attacker is based on solely on the ball position, directing the robot to the ball as depicted in Figure~\ref{fig:attacker}. Let _(x<sub>b</sub> , y<sub>b</sub> )_ denote the position of the ball.

<p align="center"><i>
Attacker = A(x<sub>b</sub> , y<sub>b</sub> )
</i></p>

<p align="center"><img src="https://fling.seas.upenn.edu/~robocup/files/figures/team_attacker.png" alt="Vision Visualizer" width=320/><br>Example potential field used by the attacker. The ball position is shown as the red circle.</p>

The defender attempts to stay between the ball and the defending goal in order to be in position to attack the ball should the current attacker lose it to the opposing team. The goal position is a function of the current ball location and defending goal location. It is also important that the defender does not interfere with the attacker while moving into position. This is captured in the potential field by applying a repulsive field around the ball. Let _(x<sub>dg</sub> , y<sub>dg</sub> )_ denote the position of the defending goal.

<p align="center"><i>
Defender = R(x<sub>b</sub> , y<sub>b</sub> ) + A((x + x<sub>dg</sub> )/2, (y + y<sub>dg</sub> )/(2))
</i></p>

<p align="center"><img src="https://fling.seas.upenn.edu/~robocup/files/figures/team_defender.png" alt="Vision Visualizer" width=320/><br>Example potential field used by the defender. The ball position is shown as the red circle.</p>

The supporter is set to position himself near the attacking goal's far post (opposite the ball location. Similar to the defender a repulsive field around the ball is used so the robot does not interfere with the attacker. Let _(x<sub>ag</sub> , y<sub>ag</sub> )_ denote the position of the attacking goal.

<p align="center"><i>
Supporter = R(x<sub>b</sub> , y<sub>b</sub> ) + A(x<sub>ag</sub> - sign(x<sub>ag</sub> )*1, -sign(y<sub>b</sub> )*1.5)
</i></p>

<p align="center"><img src="https://fling.seas.upenn.edu/~robocup/files/figures/team_supporter.png" alt="Vision Visualizer" width=320/><br>Example potential field used by the supporter. The ball position is shown as the red circle.</p>

### Ideal Positioning

Here is an example of an ideal positioning as a result of the team coordination.

<p align="center"><img src="https://fling.seas.upenn.edu/~robocup/files/figures/ideal_positioning.png" alt="Vision Visualizer" width=320/><br>Example of robot positioning during a game. Red - Attacker, Green - Defender, Blue - Supporter. The red, green and blue circles represent the ball position estimate according to each robot respectively.</p>
