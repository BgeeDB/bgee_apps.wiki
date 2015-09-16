This page aims at providing useful references about Git. 

* [Branching](#branching)
* [Advanced merge and rebase](#advanced-merge-and-rebase)
  * [Amending any commit (not only the last one)](#amending-any-commit-not-only-the-last-one)
  * [Cherry-picking a specific commit from a branch](#cherry-picking-a-specific-commit-from-a-branch)
  * [Cherry-picking several commits from a branch (and modifying them if needed)](#cherry-picking-several-commits-from-a-branch-and-modifying-them-if-needed)

## Branching
* Excellent tutorial about use of branching in Git: https://www.atlassian.com/git/tutorials/using-branches

* To push a new local branch to remote, and to make it immediately trackable, so that `git pull` and `git push` work immediately: 

```
git checkout -b <branchName>
... edit files, add and commit ...
git push -u <remote> <branchName>
```
See http://stackoverflow.com/a/6232535/1768736

* To delete a branch locally and remotely 

```
git branch -d <branchName>              #delete local branch
git push <remote> --delete <branchName> #delete from remote (e.g., 'origin')
```
Afterwards, it is recommended to make a pruning on all computers using the project, to remove obsolete tracking branches

```
git fetch <remote> --prune # Delete multiple obsolete tracking branches
git fetch <remote> -p      # Shorter

# Note, to see you remote tracking branches:
git branch -r              
```
See http://stackoverflow.com/a/23961231/1768736

* To merge branches, it is recommended to forbid fast-forward merges even if possible, to always get a specific commit for the whole merge: 

```
git merge --no-ff <targetBranch>
```

## Advanced merge and rebase

### Amending any commit (not only the last one)

To amend your last commit, you can use `git commit --amend`, but what about modifying a previous commit? (from http://stackoverflow.com/a/1186549/1768736). **Warning**: never amend a commit that has been made public on a remote repository. 

* use `git rebase -i commithash^`. 
* in the default editor, modify 'pick' to 'edit'
* make the changes you want, add them, etc, then, amend your commit and continue the rebasing: 

```
git commit --amend #add --no-edit if you don't want to edit the commit message
git rebase --continue
```

* If you wanted to split the commit, once you moved to the desired commit using rebase, you can do `git reset HEAD^`, then, pick and commit the files as you wish.

### Cherry-picking a specific commit from a branch: 

```
git checkout <branchName>
git cherry-pick 62ecb3       #hash of the targeted commit
```

### Cherry-picking several commits from a branch (and modifying them if needed)

If you'd like to cherry-pick only some specific commits from a branch, but do not want to do it manually one commit at a time, or if you'd like to modify these commits before including them: 

* You need to do a rebasing, from the branch where are the commits to cherry-pick (let's call it `branch-with-commits`), onto the branch where you want to add the commits (let's call it `master`): 

```
git checkout branch-with-commits
git rebase -i master
``` 

You will then see all the commits from `branch-with-commits` that will be rebased on top of the `master` branch commits. You can remove any commit, modify them, etc. 

* **Warning**: never rebase commits that have been push to the remote repository. In that case, create a new branch to do the rebasing: 

```
git checkout branch-with-commits
git checkout -b cherry-pick-branch
git rebase -i master
```

* During the rebasing, you can also edit a commit before including it (modify 'pick' to 'edit', see "amending a commit" above)