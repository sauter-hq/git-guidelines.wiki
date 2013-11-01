When the Quality Assurance tested everything and gave the approval to release the product on the market, simply do the following :

* Checkout the *master* branch

* Check that there are no new commits since the last version tagged:  
**final release should have been tested by the Quality Assurance**  
  * You can check it on the master branch by selecting "Current Branch" in the listbox and verifying that the very last version published is on the top level.

	![No Commits On Master](pictures/no-commits-on-master.jpg)
  * Even where that is not the case, see [Remove inadvertently pushed commits](Remove-inadvertently-pushed-commits)  

* Checkout the *release* branch (_e.g_ The release **v3.2**)

* Click on the **Git Flow** button.

* Choose the **Git Flow** action : **Finish Release**

	![Finish the final release](pictures/finish-release.jpg)

* Let everything as default but type in a message for the final tag ( *e.g.* 3.2 final)

	![Give the final release a name](pictures/finish-release-tag-and-deletebranch.jpg)

* This will end up with :
   * The *release branch* changes are merged into *master*
   * A tag named like the *release branch*

* If everything is as you wanted, simply push the *tags* and the *master* branch
	![Push the tags and the master branch to finish the release](pictures/finish-release-push-tags-and-master.jpg)
