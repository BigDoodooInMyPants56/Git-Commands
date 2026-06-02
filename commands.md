# clone
used to download an existing Git repository from a remote server to your local machine

# checkout
switches to a new branch
+ -b: used to create a new Git branch and immediately switch to it
# status
displays the current state of your working directory and staging area
# push
uploads your local repository commits to a remote repository
+ -u uploads your local commits to a remote repository and simultaneously links your current local branch to the remote branch
# pull
downloads changes from a remote repository and immediately integrates them into your current local working branch
# add
adds new or changed files from your working directory to the Git staging area
# commit
Opens your terminal's default text editor (e.g., Vim or VS Code) to write a detailed, multi-line commit message.
+ -m Commits staged changes with an inline descriptive message.
+ -a automatically stages tracked files that have been modified or deleted and then commits them in a single step
+ -am  automatically stages all modified tracking files (-a) and applies a commit message (-m)
# branch
List local branches
+ -a List all local and remote branches
+ -d Delete a merged branch safely
# merge
integrates changes from an external source branch into your current local branch