It could happens that someone does a mistakes and pushes commits that he shouldn't push on some branch. Especially this happen when making final releases with Git Flow, where you want to finish a release from a tagged commit.

   * If there are some commits in master which shouldn't be there (_i.e_ Someone pushed non-tagged commits to master) :
   * Right click on the last valid tag and click on **Reset current branch to this commit**, and select **Reset hard** ( *i.e.* If you have uncommited changes stash them )

	![Reset branch to specific commit](pictures/reset-to-tagged-commit.jpg)
	![Reset hard](pictures/reset-to-tagged-commit-hard.jpg)

   * Click on the **Git Terminal** button in the upper-right corner and type `git push origin +master:master` to reset *master* on the server.

	 ![Force push the changes](pictures/git-terminal-force-push.jpg) 
