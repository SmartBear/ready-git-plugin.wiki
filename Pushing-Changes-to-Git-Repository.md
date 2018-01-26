After you made changes to your test project, you need to push them to a Git repository. To do this:

1. In ReadyAPI, right-click the project in the Navigator panel and select **Commit or Revert Changes** from the context menu:
 ![Commit or Revert Changes Option](/SmartBear/ready-git-plugin/wiki/images/commit-or-revert-changes-option.png)

2. The **Share Changes** dialog will appear. In the dialog:
 - Select the changes you want to commit.
 - Enter the commit message.
 - Click **Commit**.
  
  ![Share Changes Dialog](/SmartBear/ready-git-plugin/wiki/images/share-changes-dialog.png)

  The changes will be committed to the repository.

If there are some merge issues, the Git plugin will ask whether you want to preserve local (_ours_) or remote (_theirs_) changes during the merge, or try a [recursive merge](https://git-scm.com/docs/merge-strategies) strategy.  
**Note:** If conflicts that cannot be resolved automatically happen during a recursive merge, the Git plugin will warn you about them. If you choose to continue automatic merging, the **affected file will no longer be valid** and ReadyAPI will ignore it. This may cause your project to become invalid.  Use external merging tools to resolve the conflicts and commit your changes, or cancel the push and select a different merge strategy.

**Tip:** Before committing and pushing your changes, we would recommend that you enable the following ReadyAPI settings and save your project:
* _Pretty print project files_ in the **Preferences > WSDL** dialog box, and 
* _Normalize line-break_ in the **Preferences > UI** dialog box.

These settings will make your project file more friendly to the "auto-merge" feature of Git.
