If your test project was updated, you need to pull the change from the Git repository to your computer. To do this:

1. In ReadyAPI, right-click the project in the Navigator panel and select **Update From Repo** from the context menu:

 ![Update From Repo Option](/SmartBear/ready-git-plugin/wiki/images/update-from-repo-option.png)

2. The Git plugin will ask you what changes to use to resolve possible merge conflicts. Select **theirs** to overwrite your changes with the data from the repository, **ours** to save your changes and discard the changes from the repository, or **[recursive](https://git-scm.com/docs/merge-strategies)** to try merging the changes in both versions.
 Click **OK**.  

The Git plugin will pull the changes from the [current branch](Switching-Branches) and resolve merge conflicts by using the selected merge strategy.
**Note:** If conflicts that cannot be resolved automatically happen during a recursive merge, the Git plugin will warn you about them. If you choose to continue automatic merging, the **affected file will no longer be valid** and ReadyAPI will ignore it. This may cause your project to become invalid. Use external merging tools to resolve the conflicts, or cancel the pull and select a different strategy.
