# How to Undo Changes

This is one of the man features of Git: it allows to restore a old version of the project, which can help when something goes wrong and it is quite unfeasible to understand why. 

In order to be able to restore the project, you should first have clear in mind "where" the updates you want to revert are, that is in which stage the updates are. In particular,

- untracked area
- stage area 
- history area (committed a staged update)

# Undo a commit

## ◀️ undo with git revert

For undoing a commit on the same developing timeline (i.e. the same branch, each branch represents a timeline of the project) you can use `git revert HEAD` which is the same thing as to "undo" the changes and then publishing another commit where the update never happened. The advantage is that *git recalls what was modified*. 

```bash
# it produces a inverse commit of HEAD
git revert HEAD

# to revert a older commit
git revert <commit_reference>
```

Notice that the wrong commit is still in the history. 

## ⚔️ undo with git reset --hard

in public repositories and branches, it is better to use `git revert` because it keeps track of the wrong commits as well. In some cases it is useful to directly delete a commit or a series of commits. 

Good for local changes, but not so much for public repos. 

```bash
# delete until the indicated commit
git reset --hard <commit_reference>
# the command deletes a sequence of commits
#    until <commit_reference> which will keep
#    to exist after the reset
```

## 👉 what about --amend?

Sometimes, instead of removing the bad commit, you could directly handle it using `git commit --amend`. 

# Useful links

- [from BitBucket docs](https://www.atlassian.com/git/tutorials/undoing-changes)