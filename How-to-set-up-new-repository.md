Here are short instructions how to setup Git repository to Github and push your code to Github.

## Important terms
Few concepts you should be familiar.
### Repository
> A repository is the most basic element of GitHub. They're easiest to imagine as a project's folder. A repository contains all of the project files (including documentation), and stores each file's revision history. Repositories can have multiple collaborators and can be either public or private.
[Github glossary](https://help.github.com/articles/github-glossary/)

### Local repository
Copy of the remote repository in your local computer. Located in a directory where you first created it.

### Remote repository
The repository which is located in some remote server, in this case on Github's servers. Contents can be viewed through Github's web user interface or repository can be *cloned* to your local computer.

### Cloning
> A clone is a copy of a repository that lives on your computer instead of on a website's server somewhere, or the act of making that copy. With your clone you can edit the files in your preferred editor and use Git to keep track of your changes without having to be online. It is, however, connected to the remote version so that changes can be synced between the two. You can push your local changes to the remote to keep them synced when you're online.

Essentially you copy the remote repository to your local machine.

## Project setup by creating repository to Github first
Likely easiest way to create a new repository is to create it first on Github, clone it to your local computer.

1. Create a new repository in Github through web user interface. This can be done via "+" sign in top of the Github website beside your user profile icon. Follow the instructions and give name to your new repository, set it as public, and check the *Initialize this repository with a README* checkbox.

2. On your new repository page, click *Clone or download* button and copy the address in shown input field. You can use either https or ssh. Https is easier but SSH is easier to use after initial configuration. [Instructions for SSH setup can be found here.](https://help.github.com/articles/connecting-to-github-with-ssh/)

3. Clone your repository to your local computer with command line (or some graphical user interface such as Sourcetree). In Rstudio, an easy way is to click *File > New Project > Version control > Git* and fill in the Repository URL you copied from Github page, and input name for project directory and its location on your computer. Click next and RStudio should create a new folder with repository set up for you! Now you can add files to your local repository freely. 

### Notes:
It is usually a good practice to create repository to a new directory rather than one with existing files.


