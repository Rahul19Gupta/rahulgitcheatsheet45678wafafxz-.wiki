# To tell git who is pushing the code
git config --global user.name <username>

# your email 
git config --global user.email <EMAIL>


# Move file from staging area to working directory
git reset HEAD~1


# status of your workspace
git status

# Untracked Files
Those files added recently to your folder and git don't have any clue about this files


# Move files to Staging Area
git add <filepath>

# To Unstage
git restore --staged <filepath>


# To clone the remote repo to local this is done only once when we start working on fresh repo
git clone


# to clean working directory
git clean -f

# history
git log


# current branch where you are
git branch

# to checkout new_branch from current branch
git checkout -b <branch_name>


# switch branch
git checkout <branch_name>


# To reset all changes and send back from staging to working directory
git reset
git restore --staged <filepath>


# Revert back from Remote Repo (Local) to Staging Area
git reset --soft HEAD~1 (1 Commit back)
git reset --soft HEAD <commit_id>


# To add all files we made a change
git add .


# Revert back from Remote Repo (Local) to Staging Area 
# Revert code from working, staging directory (It will delete permanently)
git reset --hard HEAD~1


# TroubleShooting
# To know what all happened in your working directory
git reflog

# To push Code
git push origin <branch-name>


# Revert the merged commit
git reset --hard HEAD~1
git push origin master -f

# Merge master changes to diff branch
git checkout master
git pull
git checkout branch
git merge master


# Steps to Rebase
git checkout master
git pull
git checkout branch
git rebase master


# How Squash Commits With Rebase
Squash means combine multiple commits into one single commit
git rebase -i HEAD~2 (top two commits will be squashed to one commit)

commit message
pick commit1              
squash commit2
squash commit3

commit2,commit3 --merge--> commit1

# How to edit last commit
git add missedfile
git commit --amend

# to replace last commit message
git commit --amend -m "message"

# To see changes went in last commit
git show

# How to move commit from one branch to another branch
copy commitid from 1st branch
git checkout secondbranch
git cherry-pick <commit_id>
if conflicts come resolve conflicts
git cherry-pick --continue

# What is git bisect and how to identify the fault commit from history (Binary Search Algorithm)
git bisect start
git bisect bad commit_reference
git bisect good commit_reference
check application if not working
git bisect bad
check application if working
git bisect good
# to get out of bisect mode
git bisect reset


# How to time travel to previous commit without disturbing latest commits or commits after that commit
git checkout commit_id (Detached Head State)
git checkout -b bugbranch
fix the bug
git add 
git commit
git cherry-pick commit_id

# Switch back from detach head state to attach head state
git checkout master

 
# Switch from branch1 to branch2 then branch1 chnages will come to branch2
git stash branch1
Move to branch2
Make the change
Move to branch1
git stash pop
# To remove that change from branch2
git restore <filepath>

# Who has made changes to a certain file and what changes he has made
git blame <filepath>

# To revert commit
git revert <commit_id>


# To revert already old commited file
git checkout <commit_id>~1 


# To remove commited files
git rm --cached <filepath>




























