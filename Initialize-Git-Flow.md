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
* Click on **Push** to push the changes you've made, select only the branch you are working on (e.g. new-files-format).

## Once the feature is finished you can merge back the changes into develop with Git Flow :
* Click on Git Flow
* Click on the **Finish Feature** button
* On the new window select the feature to finish and merge back in the *develop* branch. Let everything by default ( *i.e.* Rebase unchecked, Delete branch checked and Force deletion unchecked).
* Once done the **local** *feature branch* ( *e.g.* *feature/ui-redesign*) is merged into *develop* and the **local** *feature branch* is deleted, while the branch in the remote repository is not deleted. ( **Note:** You usually want to remove the remote branch later when you tag a final version and you know you don't need any changes to a current feature. )

## Merge another *feature branch* into your one :
It is possible that you are working on a *feature branch* and you need to merge the feature of another *feature branch* to be able to develop further, to do this simply do the following :
* Checkout/SwitchTo the *feature branch* you want to take as merge source ( *e.g.* *feature/new-config-files-format*)
* Checkout/SwitchTo the *feature branch* where you want to merge things in ( *e.g.* *feature/ui-redesign*) 
* Right click on the *feature branch* you want to merge ( *e.g.* *feature/new-config-files-format*) and click on **Merge feature branch into current branch**

## Prepare a release for the Quality Assurance department :
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Start New Release**
* Give the release a name corresponding to the release version ( *e.g.* v3.2 )
* Git Flow Checkout/SwitchTo automatically to the new create release branch ( *e.g.* *release/v3.2* )
* Tag the version by clicking on the *Tag* button, give it a relevant name corresponding exactly to the version you are releasing ( *e.g.* v3.2.0.8-RC1 ).
* Push the tags and the release branch.

## Make the final release for a version :
* Check that there no new commits since the last version tag in the *master* branch
   * If there are some unwanted commits, Checkout/SwitchTo *master*
   * Right click on the last valid tag and click on **Reset current branch to this commit**, and select **Reset hard** ( *i.e.* If you have uncommited changes stash them )
   * Click on the **Git Terminal** button in the upper-right corner and type `git push origin +master:master` to reset *master* on the server.
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Finish Release**
* Let everything as default but type in a message for the final tag ( *e.g.* 3.2 final)
* This will end up with :
   * The *release branch* changes are merged into *master*
   * A tag named like the *release branch*

## Make a hotfix on an existing release:
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Start New Hotfix**
* Give a name to the *hotfix branch* with the following pattern `<product-version>-patch-<patch-version>` ( *e.g.* *3.2.1-patch-1* )
   * This create a branch *hotfix/<product-version>-patch-<patch-version>* ( *e.g.* *3.2.1-patch-1* )
* Make the changes to fix the problem ( *i.e* Commits them)
* Click on the **Git Flow** button.
* Choose the **Git Flow** action : **Finish Hotfix**
* Let everything as default, eventually type a descriptive message for the tag.

## Resolve merge problems