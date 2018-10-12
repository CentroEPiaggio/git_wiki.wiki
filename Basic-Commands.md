### git clone **URL**
This command is used to download to your PC a git repository, this is how you start to collaborate to a project. You can clone the repository wherever you want in your PC, if it is a catkin ROS package, clone it in your catkin_ws/src folder.

### git checkout **BRANCH**
This is how you change branch, common branch are: *master*, where the stable version of the code is maintained, *devel*, where tests are developed and tested, and so on.

### git pull origin **BRANCH**
This is how you update your code using the last version available on the repository server, using the **BRANCH** branch. A common mistake is to pull a branch on another, this can cause problems and undesirable code merges.

### git gui
This is a graphic linux tool (sudo apt-get install git-gui) that helps to ease the code saving on the server. Follow the following steps to save your code:

1. select files you want to commit from the top list and click CTRL+T to put them in the bottom list (modifications on these files are going to be saved), use CTRL+U to put them again on the top list.
2. write a commit message such as: "First commit", "added missing file", "fixed issue related to the incredible problem", "fixed typo", and so on.
3. click **Commit**, the modifications are labeled and saved in the versioning tree
4. click **Push**, the modifications are sent to the repository server

***
You have to use the following commands if you are not using **git gui**
***

### git add **FILE**
Use this command to add files to be saved.

### git commit -m **MESSAGE**
Use this command to write a commit message such as: "First commit", "added missing file", "fixed issue related to the incredible problem", "fixed typo", and so on, the modifications are labeled and saved in the versioning tree.


### git push origin **BRANCH**
This is to send the the modifications to the repository server
