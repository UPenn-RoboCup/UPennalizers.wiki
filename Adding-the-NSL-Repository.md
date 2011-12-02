* First, clone the UPennalizers code base.  In the clone directory, run:
    * git remote add nsl [pennkey]@eniac.seas.upenn.edu:nsl-private
    * git fetch nsl

Specific Development Plan
=========================
Suppose you want to develop a feature.  Do this:
* Make a new branch:
    * git branch nsl-new-branch
    * git checkout nsl-new-branch
    * git push nsl nsl-new-branch

General Notes
=============
* To work on a pre-existing branch, type:
    * git checkout -tb nsl-existing-branch remotes/nsl/nsl-existing-branch

* Work on this branch as normal.  To commit changes and push them to the NSL repository:
    * git commit -m "My changes are ..."
    * git push nsl nsl-branch-to-push

* To add a new branch to the NSL repo
    * git branch nsl-new-branch
    * git checkout nsl-new-branch
    * git push nsl nsl-new-branch

* To Delete this branch when you have merged it to nsl-master:
    * git push nsl :branch-to-delete

* To update one nsl branches (similar to svn update)
    * git checkout nsl-branch-to-update
    * git pull nsl nsl-branch-to-update
    * To check if there are new branches:
      * git checkout master
      * git fetch nsl

* [Resetting bad recent commits](http://stackoverflow.com/questions/2016543/cant-push-after-git-reset-soft-head#2016622)
    * git push -f