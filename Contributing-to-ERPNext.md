##General Overview

We have three branches where all the work happens: 

* **master** - This is the stable branch based on which we do releases. This branch is for production. 
* **develop** - This is an unstable branch for development purposes, it has bleeding edge features and fixes, but it's not recommended for production. Bug fixes and new features go here. 
* **hotfix** - This is a branch dedicated to hotfixes on the master branch. Urgent bug fixes go here. 


Once we deem the develop branch to be stable, we merge it into the master and do a major release. The hotfix branch is solely for making urgent bug fixes on the current master branch, which we then merge into master.

We almost never push directly to master.


***


##Workflow

Contributing to ERPNext is not very different from the usual Pull Request workflow on GitHub.

###Prerequisites : 

* You need to know Git and Github basics
* You need to have a Fork of the ERPNext repository in your personal Github account 
* You need to add a `remote` for your Forked repository. `git remote add origin [your-erpnext-repo-url]`


###The Process: 

1. Make sure you're in the right branch. **develop** for adding features and **hotfix** for urgent bug fixes
2. Make your changes
3. Checkout to a new branch specifically for the changes you've made. `git checkout -b [branch-name]`
4. Make commit(s) your changes, and add a relevant commit message(s)  
5. If you have been working on sometime for a long time, you should rebase your branch with the main develop branch. `git pull upstream develop --rebase` where `upstream` is the remote name of the main repo
6. Now, push your changes to your fork. `git push origin [branch-name]`
7. You should now be able to see your pushed branch on Github, now create a pull request against the branch that you want to merge to.
8. Make sure to give a good title to your Pull Request along with adequate descriptions and screenshots (If necessary)

###Common Problems: 

* During rebase you might face _merge conflicts_. A merge conflict occurs when you have made changes to the same file that someone else has, in the commits you're pulling. You need to resolve these conflicts by picking which code you want to keep, yours or theirs. You can use `git mergetool` for help.
* Sometimes you don't have a local branch to which you want to make changes to. In that case you first run `git fetch` followed by `git checkout --track -b upstream/[branch-name]`
 

###Good practices: 

* You should rebase your branch with the branch you plan to make a PR to as often as you can. 
* Your commit messages should be precise and explain exactly what the commit does. Same goes for the PR message.
* When making a PR make sure that all your code is committed properly by checking the diffs.