# Github Introduction

Here is a quick introduction to the Github commands and operations that you should
familiarize yourself with so that all commits to repositories can be done on Github.
Some of this reference material was taken from
[CUFCTFACE](https://github.com/CUFCTFACE/face-recognition/blob/master/CONTRIBUTING.md).

## What is GitHub?

GitHub is a code hosting platform that leverage version control, making collaboration
mindless.  It allows more than one individual to work on a project simultaneously.

### Installation

If you have never used Git before, you will need to install it before continuing.  For 
Linux, git can be installed through the packages manager.  For Mac OS X, the easiest way to
install git is to first install [homebrew](http://brew.sh/) and then use the brew command.
For Windows (or if you would rather not install homebrew on Mac OS X), you will need to dual
boot your machine with Linux or install [Git Bash](https://git-scm.com/downloads).
__Do not use a GUI client for Git or Github!__ Unless you are very experienced with git,
you will very likely cause problems if you use any of the GUI clients for git
The following are the commands to install git for Linux and Mac respectively

    # Linux git installation
    sudo apt-get install git-all

    # Mac OS X git installation
    brew install git

With git installed, configure your username:

    git config --global user.name [name]
    git config --global user.email [email-address]

To get started, clone the repository to your local machine (this clones this 'Welcome' repository):

    git clone https://github.com/CUFCTL/dlbd-ci.git
    cd Welcome
    git remote add origin https://github.com/CUFCTL/dlbd-ci.git
    git push -u origin master

The last command creates an alias called "origin" which will help you pull from and to the main repo.

### Developing

As you make changes in your workspace, you can track them with `git status`.

You can also use `git diff` to show a diff of the files you have changed (use `git diff --cached` for files that 
are staged).

When you're ready to commit your changes to your local repo, use `git add [files]` to stage the changed files and 
`git commit -m [message]` to commit them. You have to have a message for every commit. Use `git status` when you 
add files to make sure they are staged.

If the files you changed are already being tracked, you can use `git commit -am [message]` to stage and commit at 
the same time.

If you screw up a commit, use `git reset HEAD^` to undo the commit (you can add more `^`'s to undo multiple 
commits). Your files will be the same, just with the uncommitted changes. Try to catch mistakes before you push 
them to the main repo, because it's a pain to undo them after that!

Try to make your commits clean and modular, e.g. make changes to add one feature or fix one bug, make sure the 
changes work, then commit them. That will make your commit message easy to write. Don't just change a bunch of 
stuff all over the place in one commit! That will make it hard for people in the future to figure out what you 
changed.

### Pulling and pushing

When you join the project, you will be given push rights to this repository. That means you have to be careful 
about pushing your changes, because everyone else can push their changes too, and if we don't push responsibly 
then there will be conflicts. With that in mind, try to stick to the following work-flow:

1. Before you develop, pull any new commits from Github:
```
git pull
```

2. Make sure no one else is working on the same code as you, but if you are working with someone else on the same 
code, you should probably coordinate in person.

3. Develop!

4. Before you commit your changes, you might want to `pull` again just in case someone pushed more commits while 
you were working.

4. Push your commits to Github:
```
git push
```

If you try to pull after committing new changes, git won't let you pull! And if you try to push but the main repo 
has new commits that you didn't pull, git won't let you push! At least not with the commands in this guide, so 
don't try to force git in these situations because you'll make a mess! Instead, you need to undo your commits 
with `git reset HEAD^` until you're on the same page as the main repo, then pull, then commit your changes and so 
on.

### Tutorials

Git tutorials can also be found abundantly online; therefore, if you are unsure of how to perform a certain
action, simply Google it, and a solution should easily be found.  Palmetto supervisors also offer Git Workshops
for anyone interested.