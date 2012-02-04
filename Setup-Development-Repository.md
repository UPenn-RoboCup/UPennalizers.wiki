* UPennalizers Development Repository built on ENIAC server and will be used for competition. You can either clone a new Development Repository or Add it to current open source folder.

Checkout New Development Repository
===================================
```
git clone [pennkey]@eniac.seas.upenn.edu:nsl-private UPennDev
```
Add Development Repository to Current Repository
================================================
* Add New Repository
```
git remote add dev [pennkey]@eniac.seas.upenn.edu:nsl-private
git fetch dev
```
* Checkout dev Master 
```
git checkout -tb dev-master remotes/dev/master
```

Development Guidance
==============================
Following Step assume that you are in master branch. Try 
```
git branch -a
```
to check if there is a * in front of master or 
```
git checkout -tb [branchName] remotes/origin/[branchName] 
```
to change the base branch.


* Make a new branch for you new feature, say a new walk:
```
    * git branch nsl-walk
    * git checkout nsl-walk
    * git push nsl nsl-walk

* Work on code here.  After you do a "git add" and "git commit", you need to put your updates back to the server
    * git push nsl nsl-walk

* If you want to merge recent changes from nsl-master, do this:
    * git checkout nsl-walk
    * git merge nsl-master
    * git push nsl nsl-walk

* If you are done with your branch and want to merge it to nsl-master, do this:
    * git checkout nsl-master
    * git merge nsl-walk
    * git push nsl nsl-master
    * If want to delete your branch after adding your feature, do this:
      * git push nsl :nsl-walk (this deletes your nsl-walk branch from the private git repo)
      * git branch -d nsl-walk (this deletes your nsl-walk branch from your local computer)

* If you want to make sure that you can see any new branches that people have made, do this:
    * git fetch nsl

* If you want to make you see deleted branches, do this:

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

* To see what is going on:
    * git remote show nsl

* [Resetting bad recent commits](http://stackoverflow.com/questions/2016543/cant-push-after-git-reset-soft-head#2016622)
    * git push -f