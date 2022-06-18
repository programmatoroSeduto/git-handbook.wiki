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

# GIT DIFF -- showing the changes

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

# GIT LOG -- project history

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

# Useful links

- [about diff and log](https://www.atlassian.com/git/tutorials/saving-changes/git-diff)