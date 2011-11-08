This describes the use and setup of a simple script to control the robot in-simulation using the keyboard.

To use the script, make a link to Test/webots_Control.lua in the Player directory. Call this 'player.lua', replacing the old 'player.lua' link.

        rm player.lua
        ln -s Test/webots_Control.lua player.lua


Once you've done this, run Webots as per usual.

Once webots is running and you've opened the nao1.wbt world file, click on the robot so that it is highlighted and get ready to control the robot.a

<ol>
  <li>Changing the robot's body position (Do this first)</li>
    <ul>
      <li>Press 7 to make the robot sit.
      <li>Press 8 to make the robot enter 'stand' position. (This must be done immediately after simulation begins      before you can interact with the robot) This will also make the robot stop walking.</li>
      <li>Press 9 to make the robot begin walking.
    </ul>
  <li>Making the robot walk</li>
    <ul>
      <li>Press i to increase forward walk velocity.
      <li>Press , to decrease forward walk velocity (even into the negatives).
<li>Press j to increase counterclockwise spin.
<li>Press l to increase clockwise spin.
<li>Press h to increase left-sidestep velocity.
<li>Press ; to increase right-sidestep velocity.
<li>Press k to walk in place.
</ul>
<li>Making the robot kick</li>
<ul>
<li>Press 1 to make the robot kick forward with its left foot.
<li>Press 2 to make the robot kick forward with its right foot.
</ul>
<li>Moving the robot's head</li>
<ul>
<li>Press w to tilt the robot's head up.
<li>Press x to tilt the robot's head down.
<li>Press a to turn the robot's head counterclockwise.
<li>Press d to turn the robot's head clockwise.
<li>Press s to return the head to zero position.
</ul>
</ol>