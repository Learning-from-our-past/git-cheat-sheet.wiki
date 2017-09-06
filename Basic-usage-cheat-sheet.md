At the beginning Git might be a bit overwhelming but after a while the basic usage should become quite straightforward. You just need to understand few basic concepts and terms. Most common terms are explained here as well as the most common work flows you'll need. In the examples *RStudio* Git client is used but you may as well use any other client such as Sourcetree or command line. Some tasks still require a bit of command line magic but don't worry, it is not that difficult :)

## Important terms and concepts
[Github Glossary](https://help.github.com/articles/github-glossary/) has excellent short explanations of most terms, so you probably should peek there too. Here are the most important ones though.

### Commit
> A commit, or "revision", is an individual change to a file (or set of files). It's like when you save a file, except with Git, every time you save it creates a unique ID (a.k.a. the "SHA" or "hash") that allows you to keep record of what changes were made when and by who. Commits usually contain a commit message which is a brief description of what changes were made.

Basically commit is an unit of changes in your Git history of changes. Each time you have done a new feature, or something important, you should create a new commit with descriptive commit message explaining what you did and why. This helps you and other people looking through your code to figure out what you did back in 12.7.2017 seven months ago and why :slightly_smiling_face: 

### Staging
When you are ready to commit your changes, you have to select files or lines of code you want to commit. This is called staging. Only changes which are staged will be added to your new commit.

### Pushing
Updating your remote repository is called pushing. During pushing, your local repository's commits are pushed to the remote repository. 

### Pulling
When starting to work on your local computer, you likely want to have the freshest copy from the remote repository. Pulling is the opposite of pushing, basically you fetch the version of files from remote repository. Note that this will work only if the remote has changes you do not have in your local computer. This means that you **do not** lose your local commits or changes even if they are not in the remote so trying to pull is usually safe operation.

## Making a commit and pushing changes to Github
Here is the most basic work flow of things you have to do each time you have made changes you want to show in the Github.

1. Edit your code to do whatever you want.
2. In RStudio click *Tools > Version Control > Commit*
3. In Opening window you see list of files you have changed and on top left. Check the "Staged" checkbox for all files you wish to commit. Or stage individual lines in the difference listing.
4. Write a descriptive commit message on the top right text field. Usually it is a good idea to write what you did and why. For example:
> Add linear correlation listing between attributes
> Listed correlations between different attributes in data to figure out if there is any strong linear correlations.
5. Click Commit. Then click "Push" button on top right corner of the window to push your new commit to the Github.

Note that you can do any amount of commits before pushing them to the Github.


