# Git Project Browsing and Labeling

i.e. how to 

- select commits
- select branches
- labeling commits
- do versioning
- read and use logs

And what you need for freely exloring a Git repository. 

## What is a commit

A commit is a file with a SHA-1 checksum for name. It is stored into the folder `.git` inside the repository. 

## How to point to a commit

- using the chechsum, see git log
- using the first 6 characters of a checksum
- using the branch name
- using the HEAD pointer (it indicates the current branch)
- using the labels
- relatively to one other commit, e.g. `HEAD~3` means *3 commits before HEAD*

# GIT STATUS -- current repo status

This command provides informations about the current status of the repository. In particular,

- the branch you're in
- if there are files in the staging area

## Simple call

```bash
git status
```

# GIT DIFF -- showing the changes between commits

This command allows to understand (via console) what changes between one project step and another one. Take into account this symbols:

- `++` : the lines in the second file
- `--` : the lines in the first file
- `@@ -1 +1 @@` : it indicates that (-1) one line has been removed from the first file and (+1) one line was added to the second one. 
- another example: `@@ -34,6 +34,8 @@` 6 lines changed in the first file starting from line 34, and 8 lines changed in the second file starting from 34. 

## diff between two commits

```bash
git diff <label_commit_A> <label_commit_B>

# in particular, using the current HEAD commit, 
git diff HEAD <label_commit_B>
```

## diff between staging area and another commit

```bash
git diff --cached <label_other_commit>

# a synonimous
git diff --staged <label_other_commit>
```

## changes from the last commit

very very VERY simple:

```bash
git diff
```

# GIT LOG -- project history and commits checksums

this command prints the list of the commits. It is very useful because:

- it tells about the history of the project, the checkpoints
- it allows to retrieve the checksums of the commits, in order to restore a previous project status

## the best way to use it

```bash
git log --prety=oneline
```

the output has many lines; the first field is che *checksum* of the commit, which is also the very first label of the commit, indeed you can use the complete checksum as one of the files in git diff. The second one is the comment related to the commit. 

## Log about one specific file

```bash
print every commit containing updates upon a specific file
git log <this_file>
```

## Useful Git log options

- limit the number of lines: `-n <limit>`
- each commit printed in one single line: `--oneline` or also `--pretty=oneline`
- also print the differences between commits: `--stat`
- print the physical path of the commit: `-p`
- display the commits of one author: `--author=<author>`
- build a ASCII graph of the commits: `--graph --decorate --oneline`

# GIT TAG -- labeling commits

this command is used for 

- versioning: give a tag like 'v1.0' to a stable commit
- simple bookmarking (a better way than referring to commits using checksums...)

There are two types of tags:

- lightweight (few metadata, essentially simple bookmarks)
- and annotated (a lot of metadata, usually employed to do versioning and to release a stable version of the project)

## tagging -- assign a tag

this command creates a tag for the last commit. Hence, first commit the changes, *and then* launch the command. 

```bash
# create a lightweight tag
git tag <your_label>

# create a annotated tag (configure Git first!)
#    this is like a real commit
git tag -a <your_label>
#    with comment
git tag -a <your_label> -m "your message"
```

### tagging a old commit

what does it happen if your HEAD commit is not the one you want to label? No problem: just find the checksum of the commit you want to label (*the complete checksum*), and tag it. The checksum should be written as last argument. 

```bash
# create a lightweight tag
git tag <your_label> <checksum>

# create a annotated tag (configure Git first!)
#    this is like a real commit
git tag -a <your_label> <checksum>
```

### re-tagging an existent tag

Just use the `-f` option, which tells git to replace the existing tag. 
It is required since a error will be returned if you try to tag a commit which have been already tagged. 

## tag listing

it is an alternative to `git log`. 

```bash
git tag
```

## Delete a tag

```bash
# subsumed: HEAD
git tag -d 

# otherwise
git tag -d <checksum>
```

# GIT CHECKOUT -- explore commits and branches

this commands operates on files, commits and branches. In particular it can be used to see and test old commits: every time you use `git checkout` the command reverts the entire working directory to a given project status. *It can be used also to undo changes*. (if you're not interested in losting your updates, remember to stash them, or to commit them, before calling checkout)

Most of the times, `git checkout` can recognize the type of entity we're referring to. 

## Aside -- detached head

moving between branched simply moves HEAD. moving along commits instead creates a so called *detached HEAD state*. A sorto of "spectator mode": git allows you to explore the commits with a HEAD different from the real HEAD which remains on the tip of the branch. To restore this, simply to `git checkout HEAD`. 

## branch checkout

The command moves HEAD to the tip of the pointed branch. 

```bash
# go to the last commit of one given branch
git checkout <branch_name>
```

## commit checkout

this type of checkout causes git to pass into the *detached HEAD state*. 

```bash
# go to a commit (check, label, version, ...)
git checkout <commit_reference>

# to return to the correct HEAD, change branch or do this
git checkout HEAD
```

### checkout to a remote branch

```bash
# first, download the entire list of branches
git fetch --all

# then switch as usual
git checkout <branch_name>
```

# Useful links

- [about diff and log](https://www.atlassian.com/git/tutorials/saving-changes/git-diff)