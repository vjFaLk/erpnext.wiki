We have three branches where all the work happens: 

* **master** - This is the stable branch based on which we do releases. This branch is for production. 
* **develop** - This is an unstable branch for development purposes, it has bleeding edge features and fixes, but it's not recommended for production. Bug fixes and new features go here. 
* **hotfix** - This is a branch dedicated to hotfixes on the master branch. Urgent bug fixes go here. 

We have two kinds of releases : Hotfix releases and Major release 

Once we deem the develop branch to be stable, we merge it into the master and do a major release. The hotfix branch is solely for making urgent bug fixes on the current master branch, in case we don't plan to merge develop into master anytime soon. Therefore we merge the hotfix branch into master.


***


If you want to make improvements to ERPNext : 

Contributing to ERPNext is not very different from the usual Pull Request workflow on GitHub.

Prerequisites : 

* You need to have a Fork of the ERPNext repository in your personal Github account 
* You need to add a `remote` for your Forked repository. `git remote add origin [your-erpnext-repo-url]`

1. Make sure you're in the right branch. **develop** for adding features and **hotfix** for urgent bug fixes
2. Make your changes
3. Checkout to a new branch specifically for the changes you've made. `git checkout -b [branch-name]`
4a. Make commit(s) your changes, and add a relevant commit message(s)
4b. If you have been working on sometime for a long time, you should rebase your branch with the main develop branch. `git pull upstream develop --rebase` where `upstream` is the remote name of the main repo
5.  
