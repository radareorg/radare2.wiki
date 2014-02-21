When managing a git repository, and in this case: github. You will get several pull requests at the same time, and those commits will probable have the same base commit.

The problem appears when you merge those commits into the branch. Because it creates 2 commits instead of 1 because of the rebasing needed. This stores information in the git repository about the source branch of the commit, and you will probably don't need this because you want a clean git history.

The way to solve this is by using 'git cherry-pick'. This tool allows to fetch and commit a specific commit (whatever the source branch is). This way, only commits having conflicts with the current state of the code will fail to be picked.

This will be the steps needed to cherry-pick a pull request.
```
# Create a new branch named 'pullreq'
git checkout -b pullreq
# Go back 10 commits.. let's hope the pullreq is newer than this 10th commit.
git reset --hard @~10
# Pull the remote branch
git pull https://github.com/forked/project fix-stuff-branch
# Review the commits and annotate the hash of the commits
git log
# Go back to master branch
git checkout master
# Git cherry-pick
git cherry-pick 82dff36c27fbd347fc35498c164f0c72dbfd0446
git cherry-pick 91466d6879ead5eac302729065837697d30eba05
# Remove the pullreq branch
git branch -D pullreq
```

Bear in mind that sometimes the order of the commits to be cherry-picked are important. But sometimes you want to pack N commits into a single one. Keeping the author information, but (or) changing the commit message.

For those situations you will be interested in the 'git rebase' tool. Here's an example that squashes the 3 last commits from the current branch.

```
git rebase -i @~3
```
Then, the $EDITOR will be invoked and you will have to change the first word of every line except the first one to 'squash'.
```
pick 82dff36 add more x86 tests 3
pick 61410a6 add more x86 tests 2
pick 6a79ff3 add more x86 tests 1
```
Must be:
```
pick 82dff36 add more x86 tests 3
squash 61410a6 add more x86 tests 2
squash 6a79ff3 add more x86 tests 1
```

Then, another $EDITOR will be spawned and you will be able to edit the commit message for this squash.

Cherry picking a branch
-----------------------
```
cherry pick the last 5 commits from another branch:
  $ git co -b jaja
  $ git reset --hard @~20
  $ git pull ..
  $ git co master
  $ git cherry-pick jaja ..jaja~6
```