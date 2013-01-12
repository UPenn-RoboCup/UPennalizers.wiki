When implementing a major feature change, it is imperative to make use of _branch-driven development_. First, create a branch for the feature change and develop the feature on that branch. It is important to merge **master** _into_ your development branch on a regular basis (once a week or so). If you do this, your development branch will stay up to date with **master** and you can be sure that your change will not break anything that has changed in master since you created your branch.

Once you are fairly confident in the feature change you have implemented, you may merge your branch into **master**. Once you have done this, it is expected that there will still be bugs in your code--this is fine; just try and catch as many as you can before you merge. When others run across problems they can let you know.

Whenever you make a commit, make sure you _do not_ use the `-m` syntax. This will produce a one-line commit message that is of no use to anyone. Instead, set your preferred editor for git and create a full commit message. A full commit message may look something like the following:

              This commit details a change in the ball-tracking state.

              -Added a few new calculations to ballTrack.lua which helps robot to better track ball
              -Removed unnecessary comments in ballTrack.lua
              -Removed erroneous calculations from headSweep.lua
              -Made major changes to headStop.lua