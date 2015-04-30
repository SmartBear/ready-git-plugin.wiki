If a project connected to Github was updated remotely, you need to update your local copy to match the changes in the repository. Here is how you do it:

* Right-click the project and select **Update From Repo**.  
![Update From Repo Option](/SmartBear/ready-git-plugin/wiki/images/update-from-repo-option.png)

* Git plugin will ask you what changes to use to resolve possible merge conflicts. Select **theirs** to overwrite your changes, or **ours** to save your changes and discard the changes from the repository. Click **OK**.  
Git plugin will now pull the latest changes from the master branch and resolve merge conflicts if any appear.