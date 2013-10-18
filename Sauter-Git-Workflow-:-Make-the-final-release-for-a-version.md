When the Quality Assurance tested everything and gave the approval to release the product on the market, simply do the following :

* Checkout the *master* branch

* Check that there are no new commits since the last version tagged (_i.e._ If it's the case, see [Remove inadvetently pushed commits](wiki/Remove-inadvertently-pushed-commits) ) : **final release should have been tested by the Quality Assurance**  
**TODO** more exact  
**TODO** link is broken  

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
