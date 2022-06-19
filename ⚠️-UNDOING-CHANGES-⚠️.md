# How to Undo Changes

This is one of the man features of Git: it allows to restore a old version of the project, which can help when something goes wrong and it is quite unfeasible to understand why. 

In order to be able to restore the project, you should first have clear in mind "where" the updates you want to revert are, that is in which stage the updates are. In particular,

- untracked area
- stage area 
- history area (committed a staged update)

# undo unstaged changes

(clean) Note that this operation is not undo-able. 

## undo with GIT CLEAN

the main purpose of git clean is to delete untracked files from the repository. Its effect is not undo-able. Files specified in .gitignore will be ignored also by this command. 

```bash
# the common way to use this
git clean -f
# remove a specific file
git clean -f <file_to_remove>

# remove any untracked dirs
git clean -d

# "dry run": run this twice to delete something
#    the first call shows how many files are going to be deleted
#    the second one applies the clean
git clean -n

# also include the .gitignore files
git clean ... -x

# interactive mode
git clean ... -i
```

Notice that it is possible to combine the options, for example using `git clean -d -x -n` or also, very useful, `git clean -xdi`. 

### Options of Git clean

Main options:

- `-f` : force cleaning (see `git config clean.requireForce`: it requires to run `git clean` with one option amonf `-f`, `-n` or `-i`)
- `-n` : two-calls mode. First call: list of files to delete. Second call: apply deletion.
- `-i` : interactive mode (pretty much self-explainatory)

Other options:

- `-x` : include .gitignore files
- `-d` : include also folders (recursive search)

# Undo staged changes

(reset --mixed, clean, reset --hard)

# Undo a commit

(reset --hard, revert, commit --amend, checkout)

## ◀️ undo with GIT REVERT

For undoing a commit on the same developing timeline (i.e. the same branch, each branch represents a timeline of the project) you can use `git revert HEAD` which is the same thing as to "undo" the changes and then publishing another commit where the update never happened. The advantage is that *git recalls what was modified*. 

```bash
# it produces a inverse commit of HEAD
git revert HEAD

# to revert a older commit
git revert <commit_reference>
```

Notice that the wrong commit is still in the history. 

## ⚔️ undo with GIT RESET --HARD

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