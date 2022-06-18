# Welcome to the git-handbook wiki!

## What the hell is this?

The main aim of this repo is to have a cozy resource where to find all the tricks for using Git and GitHub quickly. 

Another point is to test out some of the most helpful features offered both by Git and GitHub *without becoming crazy* every time. 

## Pros and Cons

Here are some of the PROs of the GitHub Wikis:

- quickly available
- easy to edit, raw and quick
- documentation commits on another URL with respect to the working branch
- authomatic history of the updates

And some CONs:

- only for public repositories
- not easy to nest pages and to make comples indexes (maybe could be better using Sphinx or similar?)

# Git Commands - for tasks

- init a repo: init
- download/update a repo: clone, pull
- update a existing repo: pull
- track files: rm, add
- check the status of the workflow. status
- take a snapshot of the project: commit, commit --amend

# Git -- main features

- simple workflow management: track code changes, checkpoints, "stash" (and many other ways to save the status of the project)
- **restore a previous state of the program** (the main reason you want to save the status of the repo: because you can go back to one working version instead of remaking the entire program to understand what went wrong; do you remember restore points in Windows? committing is quite similar to a restore point, but in a little trickier sense...)
- "branched" workflow: make a branch and merge a branch
- communication with a remote repo to collaborate with other developers at the same project
- host a repository
- work history and modification logs, version labeling and "multiple folder" invisible storage
- project deployment as archive or others

## A note about the meaning of "saving"

when you "add" a file, or "commit" a project, or "push", or other things, we commonly say that we are *saving* the project. The term *saving* is a little more nuanced than the common meaning: git offers many ways to save the files, depending on the status of the work. This mechanisms, which at the beginning could be a little confused, is necessary to track the files and, eventually, to restore them in case of troubles. 

Here are some mechanisms offered by Git for "saving" a set of files:

- track is different to save a file: tracking a file prepares a commit
- *commit* == save locally
- *push* == save on remote
- *stash* == save locally *in a cache* (use this saving mechanism to "set apart" a change you want to develop better later on)

## the "rooms" of Git

let's start from a cloned repository with no changes compared to the original one. Understanding where you are allows you to understand how to undo changes or to move across the history of the project. 

### idle area

The very first space immediately after a init, a clone, or others. 

### the edit area

it includes the untracked updated files. Git is unable to track a history of the changes on these files, because simply we didn't track them.

This is the case of new files, or even of the ignored ones (see gitignore and other mechanisms). 

### the staging area

a file is in the stage are when you updated a file, and tracked the update, but without commit. In a nutshell, a file is in a stage area when you're updating it, and git is tracking it. 

The staging area tells Git what changes to add to the next commit. It contains the pending updates to be committed. 

### the history area

after commit, a new snapshot is added to the collection, which is the *history* area. Immediatel after a commit, the files in the stage area go back to the "idle" area. 

### The remote area

the remote area comtains the commits only and their branches. you can interact with it using pull or push.

# Useful Links

- Maybe the best giude to learn Git [here](https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud)
    - [Git basics](https://www.atlassian.com/git/tutorials/what-is-version-control)
    - [Git getting started](https://www.atlassian.com/git/tutorials/setting-up-a-repository)
    - [Collaborating on Git](https://www.atlassian.com/git/tutorials/syncing)
        - [Making a Pull Request](https://www.atlassian.com/git/tutorials/making-a-pull-request)
        - [Branches](https://www.atlassian.com/git/tutorials/using-branches)
    - [Git tricks](https://www.atlassian.com/git/tutorials/advanced-overview)

- a essential [Git cheatsheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)
---

![Adding images is easy!](https://github.githubassets.com/images/modules/logos_page/Octocat.png)