There are times where a release approved by the Quality Assurance, looking really stable still has a problem once deployed. For this you should create hotfixes, and here is how to do it:

* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Start New Hotfix**

	![Start a new Hotfix](pictures/start-new-hotfix.jpg)

* Give a name to the *hotfix branch* with the following pattern `<product-version>-patch-<patch-version>` ( *e.g.* *3.2.1-patch-1* )
   * This create a branch *hotfix/<product-version>-patch-<patch-version>* ( *e.g.* *3.2.1-patch-1* )

	![Start a new Hotfix](pictures/start-new-hotfix-givename.jpg)

* Make the changes to fix the problem ( *i.e* Commits them)
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Finish Hotfix**

	![Finish hotfix](pictures/finish-hotfix.jpg)

* Let everything as default, eventually type a descriptive message for the tag.
   * This creates a tag for the hotfix, so that you can retrieve the hotfix version later, and it also merges the hotfix in *master* and *develop*. In case the merge in *master* or *develop* is not wanted, simply reset the branch to the commit just before.

	![Finish hotfix](pictures/finish-hotfix-givename.jpg)

* Push the *tags* and the *master* and *develop* branch to confirm that the hotfix was done.
