###Some FAQs:

[I want to commit my changes, but every time I get the following error](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-faqs#i-want-to-commit-my-changes-but-every-time-i-get-the-following-error)

[I have committed my changes but no one else can get my changes](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-faqs#i-have-committed-my-changes-but-no-one-else-can-get-my-changes)

[I want to push my committed changes to the server, but I get the following error](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-faqs#i-want-to-push-my-committed-changes-to-the-server-but-i-get-the-following-error)

[Is it possible to merge binary files?](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-faqs#is-it-possible-to-merge-binary-files)

[Is it possible to lock individual branches on the server (e.g. the master-branch)?](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-faqs#is-it-possible-to-lock-individual-branches-on-the-server-eg-the-master-branch)

* ### I want to commit my changes, but every time I get the following error:

	![Forgot To Stage](pictures/forgot2stage.jpg)   
<div></div>
**-->** You have forgot to stage your changes before committing them

* ### I have committed my changes but no one else can get my changes:  
**-->** You have forgot to push your changes back to the server.  
**Note**: Committing a file only checks it into (VSS language) your local repository. To make it public on the server, you need to push the branch with these changed files, too.    

* ### I want to push my committed changes to the server, but I get the following error:

	![Forgot To Pull](pictures/forgot2pull.jpg)
<div></div>
**-->** There are some changes made by other users in your branch. You need to pull it first.

* ### Is it possible to merge binary files?  
**-->** No, there is no way to merge binaries.  
**Note**: Access databases (mdb-files) are also treated as binaries!  
          MS-Word and -Excel-documents can be merged, but its difficult

* ### Is it possible to lock individual branches on the server (e.g. the master-branch)?  
**-->** No, Git(hub) has no possibility to lock individual branches on the server.  
Git only allows you to set UACL on a whole repository, not on parts of it.  
You can only lock some local branches (client side) using git hooks. In that case you will get an error like this if you try to commit changes to your local master branch:

	![Commit Not Allowed](pictures/commit-not-allowed-using-hooks.jpg)  
<div></div>
**Disadvantage**: Project managers should not have such hooks installed, because they need to change the master branch. Alternatively they can omit these checks using a special command line option.




* ### to be continued....