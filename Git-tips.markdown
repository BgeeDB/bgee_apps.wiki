This page aims at providing useful references about Git. 

## Branching
* Excellent tutorial about use of branching in Git: https://www.atlassian.com/git/tutorials/using-branches
(with command for cherry-picking commits)

* To push a new local branch to remote, and to make it immediately trackable, so that `git pull` and `git push` work immediately: 

```
$ git checkout -b feature_branch_name
... edit files, add and commit ...
$ git push -u origin feature_branch_name
```
See http://stackoverflow.com/a/6232535/1768736

* To delete a branch locally and remotely 

```
git branch -d <branchName>            #delete local branch
git push origin --delete <branchName> #delete from 'origin' remote
```