# Working with Braches

## What *really* is a branch

A branch is a pointer, a sort of "bookmark" pointing to a particular commit. Commits are the snapshots, while branches are the bookmarks in this collection of back-linked snapshots. Below there are three commits; `master` is a branch, as `HEAD` is, and as `v1.0` is. 

![](https://git-scm.com/book/en/v2/images/branch-and-history.png)

Commands like `git commit` subsume one of these pointers, the current one. `HEAD` is a pointer to a branch, so a "pointer to pointer", the one which indicates the current pointer. 

Each commit is related to one branch. 

# Git Branch

Here are some helpful options and ways of using it. 

## Show the branches

```bash
git branch
```

## Create a new branch ...

### ... without moving HEAD

the command creates a pointer, but nothing changes: the next commit will be on the same flow. 

```bash
git branch <your-brand-new-branch>
```

### ... and switch

In order to create and switch, you should use `git checkout` and not `git branch`:

```bash
git checkout -b <your-brand-new-branch>
```

### ... from another branch and switch

```bash
git checkout -b <your-brand-new-branch> <existing-branch>
```

## Delete a branch

```bash
# normal
git checkout -d <your-branch>

# forcing
git checkout -D <your-branch>
```

# Useful links

- a decent introduction to [git branches](https://git-scm.com/book/it/v2/Git-Branching-Branches-in-a-Nutshell)
- Official documentation about [`git branch`](https://git-scm.com/docs/git-branch)
- also the documentation on [bitbucket](https://www.atlassian.com/git/tutorials/using-branches/git-checkout) is quite good