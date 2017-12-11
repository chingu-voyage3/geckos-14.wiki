<h2>Forking Workflow</h2>
<h4>1. Start</h4>
<p>1.1. On GitHub go to geckos-14 repository on chingu-voyage3 account and <b>fork</b> it to your own GitHub account.</p>
<p>1.2. Go to the forked geckos-14 repository on your own GitHub account, select <b>Clone or download</b> to get the URL.</p>
<p>1.3. On your machine do <b><i>git clone "URL"</i></b>, where "URL" is the URL you copied in the step 1.2. This will create a local clone of the geckos-14 repository from your GitHub account. If you do <i>git remote</i> from the cloned directory it should show <i>origin</i>.This means that there is currently one remote associated with your local repository. The default name is <i>origin</i>, but you could set any name for it. The origin remote now holds URL for the fork on your account and this is where you will <i>push</i> changes. </p>
<p>1.4. You need one more remote to get updates from the central project repository. This time go to the central geckos-14 repository and select <b>Clone or download</b> from there. </p>
<p>1.5. Back in your local repository do <b><i>git remote add upstream "URL"</i></b>, where URL is the URL you copied in step 1.4. This will create another remote named <i>upstream</i> and this is what you will use to <i>fetch</i> or <i>pull</i> changes from.</p>

<h4>2.Work locally</h4>
<p>Work on the master branch of your repository. It is important that you commit regularly because this allows you to roll back easily if needed and you don't lose your work. </p>
<p>Git repository consists of three parts- work tree, index or staging area and repository. You make changes in work tree, add them to index to be tracked and commit them to repository for permanent storage.</p>
<p>You can see the state of your repository if you do <i>git status</i></p>.
<p>Basically, you'll work on your files, then add them to staging area (<i>git add</i>) and commit them (<i>git commit</i>).</p>

<h4>3.Pull updates</h4>
<p>For this project we have decided to work in master branch whilst we are building the core app. You will work on the local master branch in your clone. The remotes that you added- origin and upstream - also have master branches (<i>origin/master</i> and <i>upstream/master</i>). Between other, these can be used to see where your project is in comparison with the remote repository. For example if you do <i>git commit</i>, the commit will be added to the master branch, but not to the <i>origin/master</i> or <i>upstream/master</i> and the status of you repo will be one commit ahead of the remote.</p>
<p>The remotes however do not automatically monitor changes in the remote repository. You need to do pull changes to get the latest updates. There are two ways how to do it:</p>
<p>A 1. Do <i><b>git fetch upstream</b></i> to sync <i>upstream/master</i> branch with central project repository.</p>
<p>2.You can now go to <i>upstream/master</i> branch (<i><b>git checkout upstream/master</b></i>), explore changes, etc.</p>
<p>3. Go back to your master branch (<i><b>git checkout master</i></b>) and do <i><b>git merge upstream/master</i></b>. This will sync your master branch with <i>upstream/master</i>.</p>
<p>B. Alternatively, you can do <i><b>git pull upstream</i></b>. This will perform <i>git fetch</i> + <i>git merge</i>- so update both <i>upstream/master</i> and <i>master</i> with one command. <br><br> <i> It would be good practice to always first sync the central repo/upstream/master (https://github.com/chingu-voyage3/geckos-14.git) with your local master before pushing to your remote forked repo(https://github.com/<strong>your-username</strong>/geckos-14.git) on Github</i></p> 

<h4>Inspecting Pull Requests locally<strong>(this is only for inspecting purposes, no editing, to avoid complex merge conflicts)</strong></h4>
<p> If you would like to inspect a PR locally before it is accepted by other team members to be merged into the central repo on Github, you can do this by adding a remote URL for each team member with the command <b><i>git remote add desired-name https://github.com/teammate-username/geckos-14.git</i></b>. For example, to add Yassine's forked remote repo, you use the command <b><i>git remote add yassine https://github.com/yassinej/geckos-14,git </i></b> and then to pull, you must specify the branch: <b><i>git pull yassine master</i></b>, this way you can inspect PRs locally before they are accepted by all team members </p>

<h5>Solving a merge conflict</h5>
<p>Conflicting changes such as changes to the same line of a file will result in a merge conflict when you attempt to <i>merge</i> or <i>pull</i>. In this case git will abort the merge and display an error message that will tell that there is a merge conflict and in which file. You can also do <i><b>git status</b></i> and it will show if there is a merge conflict and in which file(s).</p>
<p>To solve it:</p>
<p>1. Open file in your editor. You'll see the conflicting lines in different versions separated by markup.</p>
<p>2. Edit the file as you would like it to appear and delete all the markup.</p>
<p>3. Add and commit the file (<i>git add "filename"</i>, <i>git commit -m "msg"</i>) and this will also complete the merge.</p>

<h4>4.Pushing updates</h4>
<p>4.1 Make sure that you have added and committed all the changes and pulled updates from the central repository (via the <i>upstream</i> remote) before you push. (Push will also update the project fork on your github account.)</p>
<p>4.2 Do <b><i>git push origin</i></b>. This will push changes up to you own github account. Check that updates are there.</p>
<p><b>Important: you should only do <i>git push origin</i>, never <i>git push upstream</i></b></p>
<p>//SOME STUFF ABOUT TESTING HERE??</p>
<h4>5.Creating a pull request</h4>
<p>1.Go to central project repository.</p>
<p>2.Click <b>New pull request</b> under repository name, right of the branch selector.</p>
<p>3. Click on <b>Compare across forks</b></p>
<p>4. Make sure that the first part is the master branch of the central repository and second part is the master
branch of your fork</p>
<p>5.Name, description and create pull request.</p>


<h4>6.Additionally</h4>
<p><h5>Undoing changes</h5></p>
<p><b><i>git checkout "filename"</i></b>- if the file is tracked this reset changes in work tree to match the index. So the file will return to the state when it was last staged</p>
<p><b><i>git checkout "commit" "filename"</i></b>- this will reset the file to match the commit. Typical use would be <i>git checkout HEAD filename</i>- to revert uncommitted changes.</p>
<p><b><i>git revert "commit"</i></b>- revert changes introduced by "commit". Will attempt to create a new commit that reverts the changes.</p>
<p><b><i>git reset</i></b>- remove everything from staging area. Work tree remains unchanged.</p>
<p><b><i>git reset "filename"</i></b> - remove "filename" from staging area. Work tree remains unchanged.</p>
<p><b><i>git reset --hard</i></b> - reset the work tree and staging area to match most recent commit.</p>
<p><b><i>git reset "commit"</i></b> - move current branch to "commit", reset staging area, but not work tree.</p>
<p><b><i>git reset --hard "commit"</i></b> - move current branch to "commit", also reset staging area, but not work tree.</p>


<h5>Commands that you will likely use to work locally:<h5>
<p><b><i>git status</i></b>- shows the state or your repository. 'Untracked files' are files that you haven't added to the index.Do <i>git add "filename"</i> to stage them. 'Changes not staged for commit' are changes in files that are in index made after you last added them to index.  Do <i>git add "filename"</i> to stage them for the next commit. 'Changes to be commited' are the changes that will be included in the next commit. <i>git status</i> also shows on what branch you are and whether your branch is up-to-date behind or ahead of the associated remote branch.</p>
<p><b><i>git add "filename" </i></b>- add files to the index (this is also called staging). These will be included in the next commit. If you make changes to a file after staging it, you need to stage it again to include those changes in commit. <b><i>git add . </i></b> - stage everything in the repository. <b><i>git add --all</i></b>- basically this is what you'll need to use if you deleted a staged file and want to save these stages.</p>
<p><b><i>git commit -m <msg></i></b>- commit staged changes to repository. <b><i>git commit -am "msg"</i></b>- you can use this if you don't want to mess around with staging all the changes- it will commit all staged files as they are in work tree, so you don't have to do <i>git add</i> again. It will not commit files that haven't been staged though.</p>
<p><b><i>git diff</i></b> - shows difference between working tree and staging area.
<b><i>git diff --staged</i></b>- shows difference between staging area and the latest commit.
<b><i/>git diff HEAD</b></i>- shows difference between work tree and the latest commit.</p>
<h5>Some links</h5>
<p><b>Reviewing pull request</b> - https://help.github.com/articles/reviewing-proposed-changes-in-a-pull-request/</p>
<p><b>Creating a pull request from a fork</b> - https://help.github.com/articles/creating-a-pull-request-from-a-fork/</p>
<p><b>Forking workflow</b> - https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow</p>
<p><b>General Git tutorial</b> - https://www.atlassian.com/git/tutorials/</p>
