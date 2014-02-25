To import Git repositories from Visual Source Safe these are the steps to follow:


1. Launch vss2git to import the Visual Source Safe repository to a local Git repositories
   * Define the directory to the VSS-database containing the project to import
   * Define the Project path (VSS-path) to the project you want to extract in a directory (respect the case-sensitive spelling)
   * Define __Output Settings > Directory__ to the path of the the new git repository to create
   * You need write-access to the path where the log-file is placed
![Adding a new commit](pictures/vss2git-1-Eintragungen_Start.jpg)

2. Some exceptions. Here are some known problems occurring during the test-procedures:
   * You need to restart the application vss2git in case of an error (i.e. if the VSS-database is still opened in VSS)
![Adding a new commit](pictures/vss2git-2-Falls_Fehler_Neustart.jpg)
   * In case of an existing .gitignore-file, all registered files/file-types throw a message
![Adding a new commit](pictures/vss2git-3-Fehler_Wenn_gitIgnore_existiert.jpg)

2. As vss2git generates a repository containing the full-path of the previous Visual Source Safe repository:
![Adding a new commit](pictures/vss2git-4-Verzeichnis_auf_FP.jpg)

3. To do so, as Git recognize perfectly file move, simply adapt the structure of the folders by moving the files to the top level of the repository.
![Adding a new commit](pictures/vss2git-10-Inhalte_verschieben.jpg)

3. Go to SourceTreeApp, open the Git repository folder (i.e. What was chosen before as __Output Settings > Directory__) choose the __File Status__ tab and add all working directory changes to the index (i.e. Select all and drop on the __Staged Changes__ file list.
![Adding a new commit](pictures/vss2git-11-Staging.jpg)

4. Commit the changes by clicking the __Commit__ button.

3. Create a repository on github where initializing it

4. Go into SourceTreeApp and choose menu __Repository > Repository Settings...__ and add the __default remote__, that is to say *origin*. Take the *https* or *ssh* url given by Github for this remote. 
![Adding a new commit](pictures/vss2git-12a-Verknüpfung_Lokal_Master_Repository_A.jpg)
![Adding a new commit](pictures/vss2git-12b-Verknüpfung_Lokal_Master_Repository_B.jpg)

5. Rename branch *master* as *develop* (i.e. Click on branch *master* and choose menu __Rename master...__)
![Adding a new commit](pictures/vss2git-13-Master2Develop_Umbenennen.jpg)

6. Create .gitignore from this model : click here. **CHECK THIS**

7. Finish by pushing the different refs by clicking __Push__ and choosing to __Select all__ refs.
![Adding a new commit](pictures/vss2git-14-Push_Lokal2Server.jpg)

8. At the end you should set the develop branch as the default branch on the remote repository. This is useful when cloning a repository, because you will then check out the develop branch. This is the same procedure as it is in the case if you create a new repository from scratch.
