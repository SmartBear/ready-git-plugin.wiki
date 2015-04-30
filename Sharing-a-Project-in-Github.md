To share a project in Git, make sure that your project is a **complex project**.  Complex projects in Ready! API store tests as separate files instead of a single large XML. To make your project composite, set the **Composite Project** property to `true`.

![Composite Project property](/SmartBear/ready-git-plugin/wiki/images/composite-project.png)

Now you need to add your project to the remote repository. Right click the project and select **Save and Share Project**.

![Save and Share Project](/SmartBear/ready-git-plugin/wiki/images/save-and-share-project-option.png)

The **Share Project** dialog will appear. In this dialog you specify the the SSH or HTTPS URL and user credentials for the repository the project will be saved to.  
Enter the URL of you repository, your user name and password. Click **OK**.  
**Note:** We recommend to use a clear repository for a project.

![Share Project Dialog](/SmartBear/ready-git-plugin/wiki/images/share-project-dialog.png)

Git plugin will connect to Git repository and ask if you want to share changes using VCS. Click **Yes**.  
If you click No, you can share your changes later by using the Commit or Revert Changes option.

The **Share Changes** dialog will appear. In this dialog, select what changes to commit and enter the commit message. Click **Commit**.

![Share Changes Dialog](/SmartBear/ready-git-plugin/wiki/images/share-changes-dialog.png)

The Authenticate dialog will appear. You repository URL will already be specified, so you only need to enter user credentials. These credentials will be used afterwards when you commit any changes.  
Click **Authenticate**. Git plugin will create a commit and push it to the master branch of the repository.  
If the repository was not empty, Git plugin will suggest to merge the commit. Select **outs** to replace push project files to the repository.