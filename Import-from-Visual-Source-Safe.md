To import Git repositories from Visual Source Safe there are two ways you can follow.
### First way: Create local repository with vss2git, create remote repository afterwards and link them

[Second way see below](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/_preview#second-way-create-remote-repository-clone-it-and-fill-it-with-the-content-from-vss2git)


[Second way see below](wiki/Import-from-Visual-SourceSafe#second-way-create-remote-repository-clone-it-and-fill-it-with-the-content-from-vss2git)
#### Disadvantage
The .gitignore-file must be copied (added) manually from somewhere else.   
All files which are initially included in vss, but should be ignored, will always remain in your git respository (and tracked furthermore). Until you manually delete and/or untrack them.

#### Here are the steps to follow (the steps for the second way see below):
1. Launch vss2git to import the Visual Source Safe repository to a local Git repositories
   * Define the directory to the VSS-database containing the project to import
   * Define the Project path (VSS-path) to the project you want to extract in a directory (respect the case-sensitive spelling)
   * Define __Output Settings > Directory__ to the path of the the new git repository to create
   * You need write-access to the path where the log-file is placed
![Adding a new commit](pictures/vss2git-1-Eintragungen_Start.jpg)

2. As vss2git generates a repository containing the full-path of the previous Visual Source Safe repository:
![Adding a new commit](pictures/vss2git-4-Verzeichnis_auf_FP.jpg)

3. To do so, as Git recognize perfectly file move, simply adapt the structure of the folders by moving the files to the top level of the repository.
![Adding a new commit](pictures/vss2git-10-Inhalte_verschieben.jpg)

4. Go to SourceTreeApp, open the Git repository folder (i.e. What was chosen before as __Output Settings > Directory__) choose the __File Status__ tab and add all working directory changes to the index (i.e. Select all and drop on the __Staged Changes__ file list.
![Adding a new commit](pictures/vss2git-11-Staging.jpg)

5. Commit the changes by clicking the __Commit__ button.

6. Create a repository on github where initializing it

7. Go into SourceTreeApp and choose menu __Repository > Repository Settings...__ and add the __default remote__, that is to say *origin*. Take the *https* or *ssh* url given by Github for this remote. 
![Adding a new commit](pictures/vss2git-12a-Verknüpfung_Lokal_Master_Repository_A.jpg)
![Adding a new commit](pictures/vss2git-12b-Verknüpfung_Lokal_Master_Repository_B.jpg)

8. Rename branch *master* as *develop* (i.e. Click on branch *master* and choose menu __Rename master...__)
![Adding a new commit](pictures/vss2git-13-Master2Develop_Umbenennen.jpg)

9. Create .gitignore from this model : you have to copy it manually from somewhere else (other repository?) and commit this change. **CHECK THIS**

10. Finish by pushing the different refs by clicking __Push__ and choosing to __Select all__ refs.
![Adding a new commit](pictures/vss2git-14-Push_Lokal2Server.jpg)

11. At the end you should set the develop branch as the default branch on the remote repository. This is useful when cloning a repository, because you will then check out the develop branch. This is the same procedure as it is in the case if you create a new repository from scratch.
![Adding a new commit](pictures/make-develop-the-default-branch.jpg)   
Do not forget to add/create some teams for your repository.

## Second way: Create remote repository, clone it and fill it with the content from vss2git
#### Disadvantage
Some errors may occur during the vss2git-procedure (for each file which is included in vss but should be ignored).

#### Here are the steps to follow:
1. Create a repository on github where initializing it (follow the description in [Creating the initial repository, step 1](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-Creating-the-initial-repository)).   
Do not forget to add a .gitignore file

2. Clone this repository (see [clone repository](https://github.ch.sauter-bc.com/SBA/git-guidelines/wiki/Sauter-Git-Workflow-:-Clone-Repository)).

3. Launch vss2git to import the Visual Source Safe repository to a local Git repositories
   * Define the directory to the VSS-database containing the project to import
   * Define the Project path (VSS-path) to the project you want to extract in a directory (respect the case-sensitive spelling)
   * Define Output Settings > Directory to the path of the **cloned** git repository to fill
   * You need write-access to the path where the log-file is placed
![Adding a new commit](pictures/vss2git-1-Eintragungen_Start.jpg)

4. During the conversion some errors may occur. You will get a message for each file, which is included in vss, but should be ignored. In the following picture you will see such a message for the ".suo"-file which is erroneously included in the vss-database:
![Error message from vss2git](pictures/vss2git-2-Error_IgnoreFile.jpg)

5. As vss2git generates a repository containing the full-path of the previous Visual Source Safe repository:
![Adding a new commit](pictures/vss2git-4-Verzeichnis_auf_FP.jpg)

6. To do so, as Git recognize perfectly file move, simply adapt the structure of the folders by moving the files to the top level of the repository.
![Adding a new commit](pictures/vss2git-10-Inhalte_verschieben.jpg)

7. Go to SourceTreeApp, open the Git repository folder (i.e. What was chosen before as __Output Settings > Directory__) choose the __File Status__ tab and add all working directory changes to the index (i.e. Select all and drop on the __Staged Changes__ file list.
![Adding a new commit](pictures/vss2git-11-Staging.jpg)

8. Commit the changes by clicking the __Commit__ button.

9. Rename branch *master* as *develop* (i.e. Click on branch *master* and choose menu __Rename master...__)
![Adding a new commit](pictures/vss2git-13-Master2Develop_Umbenennen.jpg)

10. Finish by pushing the different refs by clicking __Push__ and choosing to __Select all__ refs.
![Adding a new commit](pictures/vss2git-14-Push_Lokal2Server.jpg)

11. At the end you should set the develop branch as the default branch on the remote repository. This is useful when cloning a repository, because you will then check out the develop branch. This is the same procedure as it is in the case if you create a new repository from scratch.
![Adding a new commit](pictures/make-develop-the-default-branch.jpg)   
Do not forget to add/create some teams for your repository.
