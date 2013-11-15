There are times where a release approved by the Quality Assurance, looking really stable still has a problem once deployed. For this you should create hotfixes, and here is how to do it:

1. Create an hotfix **on the basis of the very last published version** (the "normal" case).  
E.g. you are currently developing the version 3.3, your very last published version (in branch master) is version 3.2. You now have to create an hotfix/patch for this version 3.2.
   * Click on the **Git Flow** button.
   * Choose the **Git Flow** action : **Start New Hotfix**

	![Start a new Hotfix](pictures/start-new-hotfix.jpg)
   * Give a name to the *hotfix branch* with the following pattern `<product-version>-patch-<patch-version>` ( *e.g.* *3.2.1-patch-1* )  
         * This creates a branch *hotfix/<product-version>-patch-<patch-version>* ( *e.g.* *3.2.1-patch-1* ) on base of the latest 

	![Start a new Hotfix](pictures/start-new-hotfix-givename.jpg) 
2. The **rest of the workflow** is the exact same thing in both cases.
   * Make the changes to fix the problem ( *i.e* Commits them)
   * Click on the **Git Flow** button.
   * Choose the **Git Flow** action : **Finish Hotfix**

	![Finish hotfix](pictures/finish-hotfix.jpg)
   * Let everything as default, eventually type a descriptive message for the tag.
      * This creates a tag for the hotfix, so that you can retrieve the hotfix version later, and it also merges the hotfix in *master* and *develop*. In case the merge in *master* or *develop* is not wanted, simply reset the branch to the commit just before.

	![Finish hotfix](pictures/finish-hotfix-givename.jpg)
   * Push the *tags* and the *master* and *develop* branch to confirm that the hotfix was done.


3. Create an hotfix **on the basis of a previosly published version**.  
E.g. you are currently developing the version 3.3, your very last published version (in branch master) is version 3.2.1 But you have to create an hotfix/patch for an earlier published version 3.2.
   * Click on the Tag list the 3.2 Tag
   * right click on the associated entry for the tag and select create branch

        ![Start a new Hotfix](pictures/start-new-hotfix-from-old-tag.jpg) 
   * Give a name to the *hotfix branch* with the following pattern `<product-version>-patch-<patch-version>` ( *e.g.* *3.2-patch-1* ) 

        ![Start a new Hotfix](pictures/start-new-hotfix-from-old-tag-new-branch.jpg) 
  * Make the changes to fix the problem ( *i.e* Commits them) 
  * Create a tag once everything is fixed

        ![Start a new Hotfix](pictures/start-new-hotfix-from-old-tag-new-branch-add-tag.jpg) 
  * If the fix needs to be merged in develop - Never merge in Master - : 
     * Checkout Develop, select the tag of the patch (3.2-patch-1) and select merge  with "create a new commit" option activated 

        ![Start a new Hotfix](pictures/start-new-hotfix-from-old-tag-merge-branch.jpg) 
        ![Start a new Hotfix](pictures/start-new-hotfix-from-old-tag-merge-branch-commit.jpg) 
  * Delete the hotfix branch:  

        ![Start a new Hotfix](pictures/start-new-hotfix-from-old-tag-delete-branch.jpg) 
   * Push the *tags* and the *develop* branch to confirm that the hotfix was done.