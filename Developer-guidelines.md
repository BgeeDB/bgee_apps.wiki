Table of content: 
* [Git usage guidelines](#git-usage-guidelines)
* [Task definitions and assignments](#task-definitions-and-assignments)

## Git usage guidelines

### Branching model
We follow the Git branching model as described [here](http://nvie.com/posts/a-successful-git-branching-model/). In practice: 

* all development is made from the `develop` branch.
* the `master` branch contains a production-ready code; so there is no merge in this branch in daily work. 
* when working on a new feature or issue, you should create a `feature` branch, and merge it back into the `develop` branch when the work is completed.
* if a hotfix is needed, it should be branched off the `master` branch, and merged back into both the `master` and `develop` branches.
* before making a new release, and updating the production-ready code in `master`, a `release` branch is branched off the `develop` branch, in order to make the necessary tests and modifications (e.g., changing the version number). This branch should then be merged into both the `master` and `develop` branches. 

### Bgee specific guidelines: 

* Note that we do not consider mandatory to push all feature branches to repository; but branches representing lots of work must be "saved" to the repository. 
* Do not use a fast-forward merge, even if possible, when merging a feature branch containing several commits (`git merge --no-ff <targetBranch>`). This allows to see all modifications from the feature branch in one additional commit. 
* The commit message of the no-fastforward merge to the `develop` branch should contain the issue number it addresses (e.g., "see issue#xxx"). Do not close directly the issue from the commit message (our policy is to tag the issue as `resolved`, to be reviewed before closing).  

For tips about how to use git, see our [Git tips wiki page](https://gitlab.isb-sib.ch/Bgee/bgee_apps/wikis/Git-tips).

## Task definitions and assignments 

* We use the issue tracker to define and assign tasks. 
* We use labels to define task priorities: priority - low, medium, high; and effort - low, medium, high. `effort: low` should represent less than 1-2 days of work; `effort: medium` less than a week; `effort: high`, more than a week.
* When starting a task defined in an issue, you should assign it to you, so that other team members know that you are working on it. You should pick tasks in descending order of priority, then in ascending order of effort.
* When the work on an issue is completed, label it as `resolved`, to be reviewed before closing. Do not close issues directly from Git commit messages.

