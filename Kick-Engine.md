Until last year, our kicks consisted of scripted sequences of motions that were played in an open-loop fashion. We will now be transitioning to a somewhat different strategy. Instead of walking up to the ball, stopping, and kicking, the robots will be able to perform a "walking kick". ie. Kick the ball without stopping first to do so. This will require the robot to adapt its kick based on the ball position.

So far, the strategy employed by our goalie robot has been to constantly reposition itself based on the ball position in order to "cover the angles". The goalie does not react to kicks from opposing players. One of the goals of this year will be to implement motions that the goalie carries out if an opponent kicks the ball towards it. Due to the relative fragility of the robots, diving to the floor is a dangerous option. Other options will have to be explored. Further, the goalie should be able to recover quickly after it has carried out a "save". One strategy would be to have the robot spreads its legs in order to block the ball.

We define our kicks through a gyro-stabilized kick engine.  All of these files are accessible in the Config file and allows convenient parameter tweaking, and new kicks may be added easily.

## Kicking parameters

in Config file:
Parameters: (type, duration, {body position (y,x,z)}, {foot pos (y, x, z)}, foot height, foot angle)

Types:

1. Body

2. Left foot movement

3. Right foot movement

4. Left foot kick

5. Right foot kick



***Note:** Foot positions are summative; if the first command gives a foot positions of {4,2,-5}, a second command of {-4,-2,5} will bring the foot back to its original position.