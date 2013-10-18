* Before you can initialze Git Flow for a freshly cloned repository, you have to check out the branch master
(the initialization procedure of git flow needs a local copy of the branches master and develop)

	![Checkout Master](pictures/checkout-master.jpg)

This will automatically make master the active one.

* Therefore, you should immediately switch back to branch *develop* by double clicking on it.  
**Stay on this branch to develop. Never stay on branch master to develop!**  
The active branch has a checkmark in the navigation bar. You can see the active branch also in the right lower corner of the application:
	![Active Branch A](pictures/active-branch-a.jpg)  
	![Active Branch B](pictures/active-branch-b.jpg)  

* Initialize Git Flow by clicking on Git Flow and select the following for branches (these are the defaults):

> * Production branch : master
> * Development branch : develop
> * Feature branch prefix : feature/
> * Release branch prefix : release/
> * Hotfix branch prefix : hotfix/  
	![Initialize Git Flow](pictures/initialize-git-flow-config.jpg)
