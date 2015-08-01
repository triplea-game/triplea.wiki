## Tips
* Git is different from other repositories in that is distributed.
** all branches are first class citizens
** entire git repo is downloaded locally, from there your local repo is a first class citizen. Allows you to branch and commit and do everything locally. You can then push those changes to any other repository (a remote). To push to repositories you do not own, do so via a pull request (for this, find the branch you wish to have merged/pushed in the github ui, then follow the pull request prompts)
* Commits are identified by a SHA1 checksum, git commits are referred to as a "SHA" in some context

## Workflows (getting set up with)

### Create github.com account on github
pick a username, real name setting in there should be set to "Jane Doe" along with email to "janeDoe@email.com"

### Locally install git http://git-scm.com/downloads

### Locally set author and email:
`$ git config --global user.name "Jane Doe"`

`$ git config --global user.email "janeDoe@email.com"`

### Create local SSH key and upload it to github
Note, you'll create a private and public key in this step. Make sure to identify which is never share the private key, only ever share the public one.
- Generate key: https://help.github.com/articles/generating-ssh-keys/
- On github.com, in your personal settings section, look for SSH keys, it has an upload section.

### Create fork of tripleA repo on github
Done via github.com, click the "fork" button on the tripleA repo screen: https://github.com/triplea-game/triplea

### Clone your new fork locally
`git clone git@github.com:JaneDoe/triplea.git`

or, to clone into a specific folder:

`git clone git@github.com:JaneDoe/triplea.git folderName`

After doing this check the git remote repositories, it should look like this:

`$ git remote -v`

`origin	git@github.com:JaneDoe/triplea.git (fetch)`

`origin	git@github.com:JaneDoe/triplea.git (push)`


### Branching and pushing to origin (the repository fork)

| Git Command |What it does|
|---|---|
| $ git branch | shows current branch |
| $ git checkout -b *myNewBranchName*  | creates a new branch |
| $ git checkout -m *renamed_branch* | renames current branch |
| $ git push origin renamed_branch  | pushes branch to origin (your fork on github) |
| $ git push origin :renamed_branch  | deletes branch on origin (does not impact local, remote only) |
| $ git branch -d renamed_branch  | deletes branch, local only |
| $ git branch -D renamed_branch  | deletes branch, local only, -D forces deletion if there are commits on the branch not yet merged |
|---|---|

### Add tripleA repository as an upstream repository
(TODO: there might be a git@github URL for this, but maybe only for those with merge privileges)
`$ git add remote upstream https://github.com/triplea-game/triplea.git`

Now check your remote listing, should look like this:

`$ git remote -v`

`origin	git@github.com:JaneDoe/triplea.git (fetch)`

`origin	git@github.com:JaneDoe/triplea.git (push)`

`upstream	https://github.com/triplea-game/triplea.git (fetch)`

`upstream	https://github.com/triplea-game/triplea.git (push)`


### syncing your fork to the tripleA repository
The strategy is to pretty much sync your repository, then push that to the remote.

Using this listing:
`$ git remote -v`

`origin	git@github.com:JaneDoe/triplea.git (fetch)`

`origin	git@github.com:JaneDoe/triplea.git (push)`

`upstream	https://github.com/triplea-game/triplea.git (fetch)`

`upstream	https://github.com/triplea-game/triplea.git (push)`


First you need to deal with any current work. To do this first do:
`$ git stash  (see merging local branches if you want to avoid stash, stash creates an anonymous branch, puts it on a stack, then hides the work from you. You can get the work by via "stash pop")

`$ git checkout master  # switch to your master branch`

`$ git fetch origin  # update origin local contents`

`$ git merge origin/master  # this will sync your current local branch with your origin/master branch`

`$ git fetch upstream  # fetches tripleA repo contents `

`$ git merge upstream/master  # merges  tripleA repo to your current branch`

`$ git push origin master  # pushes the sync'ed changes up to your fork`

`$ git stash pop   # if you have any conflicting work stashed, you'll now have to merge work)`

### Merging between local branches

`$ git checkout -b myTemporaryBranch  # create a new branch`

`$ git commit -m "commit of stuff before merge" # for example, we're committing stuff we already have`

  Now let's say time has passed, or  for whatever reason your local 'master' branch has been updated.

`$ git merge master  # merge your local "master" branch into your current branch`


### Non-merge Update of your current branch (from origin)
`git pull --rebase`

This is the preferred way to update a local branch when it has been updated remotely. If there are merge conflicts, the pull rebase will fail, and git status will list "both modified" for each in merge conflict. 

### how to resolve merge conflicts
Also you'll need a mergetool. Opendiff is a nice one for mac, meld is working well for me on linux. You use the mergetool via:

`$ git mergetool <file_in_conflict>`
 Now use the merge tool to resolve the conflict. You should have a LHS, RHS, and a third view that shows what the output file will look like. Once done, save, and quite

`$ git add <file_in_conflict>`

`$ git commit`
   Note, it is important to not have an argument to this commit, you're telling git that you've done all merge resolutions`

### cherry pick commits between branches
`$ git cherry-pick *commit sha*`

git finds the commit identified by the SHA passed in, and applies that commit to the local branch. 