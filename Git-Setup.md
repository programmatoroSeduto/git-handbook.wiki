# Configuring Git

Here are some common operations for setting a .git repository after clone or init. 

**Best practise**: don't work only with the `git clone`; in other words, there's no need to create a new *.git* every time you want to work on the repository. Another important (annoying) consequence is that *deleting .git als involves to delete other useful settings* such as remote URLs and others. 

**best practise**: avoid yourself using `--global` ! Take your settings in a separated folder, and, at most, create a script to automatically configure your .git .

## Choose your text editor

```bash
git config core.editor "your-command"
```

## remote repositories

Why writing long URLs? Just use a name! 

```bash
# add a name ith URL
git remote add <URL-name> <URL-address>
#    you can use <URL-name> instead of the real URL where needed
#    for example, in push/pull ops

# get a URL from a URL name
git remote get-url <URL-name>

# remove a URL name
git remote rm <URL-name>
```

# Useful links

- official docs about [`git config`](https://git-scm.com/docs/git-config)
- a more friendly page about [`git config`](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-config)