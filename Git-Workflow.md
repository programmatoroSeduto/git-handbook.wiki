# Git Workflows

Here are some common ways to manually work with Git. The steps are always the same:

- download/init/pull the repo
- ...working phase...
- tracking and commit 
- push

Notice that this workflow combines two kinds of operation:

- pull/push : the operations enabling to interact with a online Version Control System
- local Git workflow : the way you really work with Git and GitHub, your job

# The most common workflow -- clone update push

use this workflow when te repository already exists, and you just want to update it with something new. 

## 1 -- Clone

Just download the files from the repository you're working on. `git clone` has two optional fields:

- `-b <branch>` : the branch yo want to clone; if not given, *main* is supposed
- the last field indicate where you want to copy the files; if not set, the command creates a new folder named as the repository, which contains all your files. 

```bash
# 1 -- clone the repo
#    just the first field is mandatory; the others are optional
git clone <your-repo-link> -b <the-starting-branch> <where-to-clone>
```

## 2 -- working on the code

It is not needed to track the files you're modifying. **Except when you delete a non-empty folder** : in that case, you should remove it using `git rm -rf <folder_name>`. 

```bash
# 2 -- do your job ()
#    track a new file (not needed) use
git add <file-path>
#    remove a simple file (not needed) use
git rm <file-path>
#    to remove a folder (STRONGLY SUGGESTED) use
git rm -rf <folder>
```

## 3 -- track the changes

In this step, we're telling Git which files have been updated. 

```bash
# ALWAYS CHECK THE STATUS BEFORE STARTING
git status
#    check the branch
#    and check the modified files

#    usually, this is enough
git add *
#    otherwise, follow the step 2
#    to manually track the updates
```

## 4 -- commit time!

A *commit* is a sort of checkpoint. *Before beginning to work with the code, I strongly suggest to think a bit on what is the objective you want to achieve, and only after having clear in mind that, to start coding.* Otherwise, your commits risk to be pointless, or not well-formed, ending up complicating the review.

Another best practice is to use branching, merging, and other things, in order to avoid conflicts or other annoying situations. 

```bash
# 4 -- commit 
#    take a snapshot of the project
git commit -m "briefly explain your commit..."
#    otherwise, the following opens up the editor
git commit
#    in case, choose the editor with the following:
git config code.editor "my-preferred-editor"
#    for instance,
# git config code.editor "gedit"
# git config code.editor "code"
```

### Commit with --amend

It could happen to make a commit, and immediately after to realize of having written a bad commit comment, or to have committed a incomplete file. Instead of redoing the commit deleting the previous one, you can "correct" the current commit with

```bash
git commit --amend --m "this is a new comment"
```

VERY IMPORTANT TO NOTICE! the current commit will be deleted, and replaced with the commit of the actually tracked files. If you only want to rename the commit, move the commit first. 

### Add and Commit

the command `git commit -a` is equivalent to the sequence `git add *` then `git commit`. 

## 5 -- update the remote repo

The commit is a local operation. After that, we have to send the new state of the repo to GitHub or other system, with this command:

```bash
# 5 -- push
git push <your-repo-URL> <your-working-branch>
```

# Useful Links

- [about --amend](https://www.atlassian.com/it/git/tutorials/rewriting-history)