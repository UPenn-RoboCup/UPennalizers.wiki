First, clone the UPennalizers code base.  In the clone directory, run:

git remote add nsl [pennkey]@eniac.seas.upenn.edu:NSL_Clone

git fetch nsl

To work on a pre-existing branch, type:

git checkout -tb nsl-master remotes/nsl/nsl-master

Work on this branch as normal


To add a new branch to the NSL repo

git branch nsl-new-branch

git checkout nsl-new-branch

git push nsl nsl-new-branch