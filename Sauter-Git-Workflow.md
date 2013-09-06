* Clone your repo, this will check out branch *master*

	![Copy https repository url in Github Web Interface](pictures/clone-repo-copy-https-url.jpg)
	![Clone the repository with SourceTreeApp](pictures/clone-repo-in-sourcetreeapp.jpg)

* Checkout branch *develop* and **stay on it to develop**

	![Checkout branch develop](pictures/checkout-branch-develop.jpg)

## Initialize Git Flow by clicking on Git Flow and select the following for branches:

Note that Git Flow should always be initialized, as it is a local configuration to ease the workflow.

* Production branch : master
* Development branch : develop
* Feature branch prefix : feature/
* Release branch prefix : release/
* Hotfix branch prefix : hotfix/

	![Initialize Git Flow](pictures/initialize-git-flow-config.jpg)

## Working on a new experimental feature:

* If not already on the branch *develop*, check it out (i.e. Checkout).

	![Checkout the Develop Branch](pictures/checkout-branch-develop.jpg)

* Pull the new state to be up-to-date (let everything by default).

	![Pull the new state to be up-to-date](pictures/pull-to-be-uptodate.jpg)

* Click on **Git Flow** and select the *Start New Feature* button

	![Click on start new Feature](pictures/click-on-startnewfeature.jpg)

* Enter *Feature Name* branch (i.e. Separate words with the character "-"), this could be for example new-files-format

	![Enter the new feature name](pictures/click-on-startnewfeature-entername.jpg)

* Let the default *Start at: Latest development branch*, this should begin on the tip of the *develop* branch.

* Click on **Push** to push the changes you've made, select only the branch you are working on (e.g. new-files-format).

	![Push changes](pictures/push-changes.jpg)


## Working on an existing feature :

* Checkout the branch you want to work-on (e.g. new-files-format)
* Make your changes
* Commit by clicking on the **Commit** button in the upper left corner and stage the files to be changed, then finish the commit edition by clicking on **Commit** in the bottom right corner.

	![Commit changes on a new feature](pictures/commit-changes.jpg)

* Click on **Pull** to get others developers changes and to be able to **Push**

	![Pull to get others developers state](pictures/pull-to-check-changes-before-commit.jpg)

* Click on **Push** to push the changes you've made, select only the branch you are working on (e.g. new-files-format).


## Once the feature is finished you can merge back the changes into develop with Git Flow :
* Click on Git Flow
* Click on the **Finish Feature** button

	![Finish a feature](pictures/finish-feature.jpg)

* On the new window select the feature to finish and merge back in the *develop* branch. Let everything by default ( *i.e.* Rebase unchecked, Delete branch checked and Force deletion unchecked).

	![Confirm the feature finish, deleting the branch which was used for the feature](pictures/finish-feature-confirm.jpg)

* Once done the **local** *feature branch* ( *e.g.* *feature/ui-redesign*) is merged into *develop* and the **local** *feature branch* is deleted, while the branch in the remote repository is not deleted. ( **Note:** You usually want to remove the remote branch later when you tag a final version and you know you don't need any changes to a current feature. )
* Click on **Push** to push the changes you've made, select only the develop branch, as it's the branch you want to share with others developers : you just merged the *feature* branch into *develop*


## Merge another *feature branch* into your one :
It is possible that you are working on a *feature branch* and you need to merge the feature of another *feature branch* to be able to develop further, to do this simply do the following :

* Checkout the *feature branch* you want to take as merge source ( *e.g.* *feature/new-config-files-format*)

	![Checkout the branch you want to merge](pictures/checkout-other-featurebranch-you-wanttomerge.jpg)

* Checkout the *feature branch* where you want to merge things in ( *e.g.* *feature/ui-redesign*) 

	![Checkout the branch you want to have as result of the merge](pictures/checkout-featurebranch-you-wanttomerge-otherone-into.jpg)

* Right click on the *feature branch* you want to merge ( *e.g.* *feature/new-config-files-format*) and click on **Merge feature branch into current branch**

	![Merge the other branch in the currently checked-out one](pictures/merge-featurebranch.jpg)



## Prepare a release for the Quality Assurance department :
* Checkout branch *develop* first, otherwise you won't be able to create a new release.
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Start New Release**

	![Start a new Release](pictures/start-new-release.jpg)

* Give the release a name corresponding to the release version ( *e.g.* v3.2 )

	![Give a name to the release you are creating](pictures/start-new-release-givename.jpg)

* Git Flow checks automatically out the freshly created release branch ( *e.g.* *release/v3.2* )
* Tag the version by clicking on the *Tag* button, give it a relevant name corresponding exactly to the version you are releasing ( *e.g.* v3.2.0.8-RC1 ).

	![Tag the version you created](pictures/tag-the-release-version.jpg)

* Push the tags and the release branch.

	![Push the release branch and the related tags](pictures/push-release-and-tags.jpg)


## Make the final release for a version :
* Checkout the *master* branch
* Check that there are no new commits since the last version tagged (_i.e._ If it's the case, see [Remove inadvetently pushed commits](wiki/Remove-inadvertently-pushed-commits) ) : **final release should have been tested by the Quality Assurance** 
* Checkout the *release* branch (_e.g_ The release **v3.2**)
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Finish Release**

	![Finish the final release](pictures/finish-release.jpg)

* Let everything as default but type in a message for the final tag ( *e.g.* 3.2 final)

	![Give the final release a name](pictures/finish-release.jpg)

* This will end up with :
   * The *release branch* changes are merged into *master*
   * A tag named like the *release branch*

* If everything is as you wanted, simply push the *tags* and the *master* branch
	![Push the tags and the master branch to finish the release](pictures/finish-release-push-tags-and-master.jpg)


## Make a hotfix on an existing release:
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

## Resolve merge problems
