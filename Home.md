## Managing Remotes
* show connected remotes   
  `git remote -v`

* show a specific remote  
  `git remote show <remote>`

* remove a remote  
  `git remote remove <remote>`

* rename a remote  
  'git remote rename <old-name> <new-name>`

## Working with Remote Branches
* Set current branch to track a remote branch
  `git branch --set-upstream-to=<remote>/<branch>

* For new branches in the remote
  Make sure your working tree is clean (commit/stash/revert) as req'd  
  Retrieve the upstream branch  
  `git fetch <remote>`  
  create and switch to a the new local branch  
  `git checkout -b <new-local-branch> <remote>/<remote-branch>`  
  Make changes, when you're ready to push the new branch...  
  'git push -u <remote> <remote-branch>` (think tracking will let you eliminate the -u)

* Rename a branch on the remote
  You just have to create a new local branch, with the desired name, push it to the remote, then delete the old branch.   
  'git branch <new-branch-name> <remote>/<old-branch-name>`  
  `git push origin --set-upstream <new-branch-name>`  
  'git push origin :<old-branch-name>`  
  Then to see the old branch name, each client of the repo...  
  'git fetch origin`  
  'git remote prune origin`
