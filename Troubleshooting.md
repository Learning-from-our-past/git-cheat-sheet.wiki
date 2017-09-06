When starting with Git, you likely encounter some issues eventually. Just stay calm and try to figure what is wrong. Git is really common tool, so internet is full of information about different problems people have had with it. So first thing you should do is to check the error messages and try to search help with Google.

That being said, here is few common issues you might run into.

## Git complains that remote is not set or it seems to try to push into wrong repository
Likely the reason is that you never set the remote repository path or that you copied a folder which contained already a Git repository with remote path set. In latter case remember you should usually create a new directory from scratch when creating a new repository. Either way, you need to set the remote path properly.

In RStudio click *Tools > Shell* and on command line run the following command:
`git remote set-url origin https://github.com/USERNAME/REPOSITORY.git` Just replace the end part with url to your repository.

## My repository uses https connection but I'd like to use SSH instead
Just follow this [guide](https://help.github.com/articles/changing-a-remote-s-url/)

## Git complains that it failed to push the changes to remote repository with error rejected
Usually this happens when your change history in remote repository and your local computer have diverged. What this means is that the remote repository contains commits, which are not in your local repository and your repository contains commits which are not in the remote. Often the reason is that someone else pushed commits to the remote and you should have pulled their changes before your own changes.

### How to (mostly) avoid when working alone or with occasional collaborator
If you use multiple computers, just always try to pull the changes from the remote at the beginning of your work session. This makes sure that you always have up to date version of code in your local repository. You can pull the changes in RStudio's *Tools > Version Control > Pull branches*.

### How to solve
Ok, so you got the error so what can you do now?