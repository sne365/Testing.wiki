# Terms
* Directory-> Folder
* Repository-> Where a project is maintained
Github-> A website where your repository is available online which provides a link for cloning.
Remote repo-> is the repo in the Github, bitbucket 
Git-> is CLI for Github
Git keeps track of changes to text, allowing to go back and forth of version to manage source code.scm,vcm
# Git Commands
git clone
git add
git commit
git push
git pull
git config --global user.name  "test name"
git config --global user.email  "test@test.com"

git config user.email   to get the details of email

.gitconfig file has the details of configurations we have set

git help <cmd> will give all the details of usage of cmd
git help cherry-pick is same as man git-cherry-pick


Git config 
Git config with no options will access the project-level config file.

git init ->to initiate a git repository and it has .git folder in the current folder

git add .-> adds all changes we made from current folder(directory)
git commit -m "updated file message" -> to commit changes
practises for commit messages

It should be single line 50 characters
Multiple line should have 72 characters in single line
Messgae should be present tense
 

git log -> all commits from the latest commit at the top of the working branch
every commit has unique id 

git log -n 5 -> 5 most recent commit
git log --since=2019-01-01 -> all commit since the given date
git log --author="test"
git log --grep="commit msg" -> all commit matching the grep 

### flow 

 git repo<br />
       &nbsp;&nbsp;&nbsp;↑ commit <br />
staging index <br />
       &nbsp;&nbsp;&nbsp;↑ add <br />
working directory <br />


***

HEAD pointer -> it points to where we last committed in the repository. 
Inside .git/HEAD folder we can see to which commit the HEAD is pointing.

Reason for force push:
Ignore the differences between the remote version and push my local version.

git log origin/master-> logs the commits details of master

git show ->content changes of the specified commit and details. 

git reset --hard origin/master -> to reset working directory in sync with master due to some forced push by collaborator

git fetch revert

git commit -m "commit message"

git push origin <branchname>

git status

git checkout <branchname>

