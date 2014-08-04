1. Create a repository on Github (this will create the master branch)

	![Create New Repository](pictures/create-new-repository.jpg)  
> You have to give this new repository a name ( See [Git Naming Guidelines](git-naming-guidelines) )
> You should add a description  
> All our development repositories are private
> Initialize the repository with a _README.md_ file
> You may add a .gitignore file 

Then continue with :

* [SourceTree](./Sauter-Git-Workflow-:-Creating-the-initial-repository#sourcetree)
* [Command Line](./Sauter-Git-Workflow-:-Creating-the-initial-repository#command-line) 

# SourceTree

2. Launch SourceTree and clone this repository, if it does not yet exist in your local workspace. See [clone repository](./Sauter-Git-Workflow-:-Clone-Repository)

3. Create a branch *develop*. This will be the default branch we use and select the checkbox *Checkout New Branch* to start working on it.

	![Create New Branch](pictures/create-new-branch.jpg)

4. Push the branches by clicking on *Push* and choose *Select All* to push all branches.

	![Push All Branches](pictures/push-all-branches.jpg)

# Command Line

2. Clone the repository
  ```sh
  git clone reporsitory-url/repo-name.git
  ```

  ```verbatim
  Cloning into 'repo-name'...
  done.
  Checking out files: 100% (111/111), done.
  ```

3. Create a branch *develop*. This will be the default branch (you can set it later on github in the repository settings).

  ```sh
  git checkout -b develop
  ```

  ```verbatim
  Switched to a new branch 'develop'
  ```

4. Push everything online

  ```sh
  git push origin --all
  ```
