# In this page

- git config:
    - choose your preferred editor
    - .gitconfig file, options --local, --global and --machine, option --edit
    - user options
- command aliases
- remotes
- .gitignore file

# Configuring Git

Here are some common operations for setting a .git repository after clone or init. 

**Best practise**: don't work only with the `git clone`; in other words, there's no need to create a new *.git* every time you want to work on the repository. Another important (annoying) consequence is that *deleting .git als involves to delete other useful settings* such as remote URLs and others. 

**best practise**: avoid yourself using `--global` ! Take your settings in a separated folder, and, at most, create a script to automatically configure your .git .

# GIT CONFIG -- set up your Git environment

git config is the main tool to configure the repository. 

- the command `git config` modifies a `.gitconfig` file inside the repository; it alters the global one with the option `--global`
- **GET** : just write 3 words, for instance `git config user.name`
- **SET** : add also a string value at the end of the command, `git config user.name "my name"`
- `--local` to interact with the local `.gitconfig` (local level), `--global` to interact with the global `.gitconfig` (user level), `--system` is the uppermost level (machine level)

## very common configuration options for git config

- user.email "email"
- user.name "name"
- text editor: core.editor "editor"
- terminal colored output: color.ui {true, false}

## Choose your text editor

```bash
git config core.editor "your-command"
```

Options for some common text editors:

- ATOM `git config --global core.editor "atom --wait"`
- EMACS `git config --global core.editor "emacs"`
- NANO `git config --global core.editor "nano -w"`
- VIM (default) `git config --global core.editor "vim"`
- TEXTMATE `git config --global core.editor "mate -w"`

## Using aliases

An alias is a shorter command, or a command running a sequenc eof real commands. In other words, you can create an alias (a shrt command) to run a task, a sequence of commands, saving time during the work. 

```bash
# ES: create alias 'ci' -> 'commit'
#    notice how the commands are written
git config alias.ci commit

# ES: commit with amend (alias in alias)
#    'amend' -> 'ci' --amend -> commit --amend
git config alias.amend ci --amend
```
to use an alias, simply write `git <your alias> <other commands>`. An alias is just a replacement of the strings following the bash command `git`, just macros!

## Open up the config file

The command opens the file up with your preferred `core.editor`.

```bash
git config --global --edit
```

# remote repositories with git remote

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

# .gitignore files

Put this file inside the root folder of the repository. For a deeper explaination of how .gitignore works, see the official documentation. 

## .gitignore syntax

Just a little of syntax:

- **comments**
    
    ```bash
    # this is a comment
    ```
    
- **all files with that extension**
    
    ```bash
    *.log
    ```
    
- **all the files inside a given folder** from the root folder of the repository
    
    ```bash
    logs/*
    ```
    
- **negation** allows you to add exceptions to a rule. Here's an example:
    
    ```bash
    # exclude everything in the log folder ...
    logs/*
    
    # ...EXCEPT this file
    !logs/my_preferred_log.log
    ```
    
- just notice that you can combine these notations: the symbol `*` it's similar to the one in the Linux bash. 
    
    ```bash
    */log_*.log
    ```
    
## Notice -- how to manage file tracking with .gitignore

- Git will *not* ignore the file if you've already committed it. You have to untrack it first, then it will be ignored. `git rm --cached <file_to_ignore>`

## Check if .gitignore is working

```bash
git check-ignore -v
```

## commit a .gitignore file

by default Git will not automatically track the .gitignore file. However sometimes you want to save this file alongside with the repository; in this case, you have to track it manually using `git add .gitignore`. 

# Useful links

- official docs about [`git config`](https://git-scm.com/docs/git-config)
- a more friendly page about [`git config`](https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-config)
- a tool for authomatically generating a .gitignore file depending on your project, [here](https://www.toptal.com/developers/gitignore)
- official (awful) notes about the [`.gitignore` file](https://git-scm.com/docs/gitignore)
- a very good guide to [`.gitignore` files](https://www.pluralsight.com/guides/how-to-use-gitignore-file)