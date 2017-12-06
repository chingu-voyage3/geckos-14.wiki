<h2>Forking Workflow</h2>
<h4>Start</h4>
<p>1. On GitHub go to geckos-14 repository on chingu-voyage3 account and <b>fork</b> it to your own GitHub account.</p>
<p>2. Go to the forked geckos-14 repository on your own GitHub account, select <b>Clone or download</b> to get the URL.</p>
<p>3. On your machine do <b><i>git clone "URL"</i></b>, where "URL" is the URL you copied in the step 2. This will create a local clone of the geckos-14 repository from your GitHub account. If you do <i>git remote</i> from the cloned directory it should show <i>origin</i>.This means that there is one remote associated with that repository. The default name is origin, but you could set any name for it. The origin remote now holds URL for the fork on your account and this is where you will push changes. </p><p>4.You need one more remote to get updates from the central project repository. This time go to the central geckos-14 repository and select <b>Clone or download</b> from there. </p><p>5.Back in your local repository do <b><i>git add remote upstream "URL"</i></b>, where URL is the URL you copied in step 4. This will create another remote named upstream and this is what you will use to <i>fetch</i> or <i>pull</i> changes from.</p>

<h4>Work locally</h4>
<p>Work on the master branch of your repository. It is important that you commit regularly because this allows you to roll back easily if needed and you don't lose your work. </p>
<p>Git repository consists of three parts- work tree, index or staging area and repository. You make changes in work tree, add them to index to be tracked and commit them to repository for permanent storage.</p>
<p>You can see the state of your repository if you do <i>git status</i></p>.
<p>Basically, you'll work on your files, then add them to staging area (<i>git add</i>) and commit them (<i>git commit</i>).</p>
<p><b>Commands that you will likely use:</b></p>
<p><b><i>git status</i></b>- shows the state or your repository. 'Untracked files' are files that you haven't added to the index.Do <i>git add "filename"</i> to stage them. 'Changes not staged for commit' are changes in files that are in index made after you last added them to index.  Do <i>git add "filename"</i> to stage them for the next commit. 'Changes to be commited' are the changes that will be included in the next commit. <i>git status</i> also shows on what branch you are and whether your branch is up-to-date behind or ahead of the associated remote branch.</p>
<p><b><i>git add "filename" </i></b>- add files to the index (this is also called staging). These will be included in the next commit. If you make changes to a file after staging it, you need to stage it again to include those changes in commit. <b><i>git add . </i></b> - stage everything in the repository. <b><i>git add --all</i></b>- basically this is what you'll need to use if you deleted a staged file and want to save these stages.</p>
<p><b><i>git commit -m <msg></i></b>- commit staged changes to repository. <b><i>git commit -am "msg"</i></b>- you can use this if you don't want to mess around with staging all the changes- it will commit all staged files as they are in work tree, so you don't have to do <i>git add</i> again. It will not commit files that haven't been staged though.</p>
<p><b><i>git diff</i></b> - shows difference between working tree and staging area.
<b><i>git diff --staged</i></b>- shows difference between staging area and the latest commit.
<b><i/>git diff HEAD</b></i>- shows difference between work tree and the latest commit.</p>

