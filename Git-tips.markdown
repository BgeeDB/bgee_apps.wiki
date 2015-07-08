This page aims at providing useful references about Git. 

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

* To "cherry-pick" a specific commit from another branch: 

```
git checkout <targetBranch>
git cherry-pick 62ecb3       #hash of the targeted commit
```

* To merge branches, it is recommended to forbid fast-forward merges even if possible, to always get a specific commit for the whole merge: 

```
git merge --no-ff <targetBranch>
```