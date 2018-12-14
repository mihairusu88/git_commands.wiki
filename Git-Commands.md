### Initialize a local Git repository
***
* `git init`
### Create a local copy of a remote repository
***
* `git clone https://github.com/[username]/[repository].git`
* `git clone ssh://git@github.com/[username]/[repository].git`<br/><br />
**E.g:** `git clone https://github.com/mihairusu88/learn-docker.git`<br />
**E.g:** `git clone ssh://git@github.com/mihairusu88/learn-docker.git`<br />
### Check status
***
* `git status`
### Adding files
***
* `git add [filename]` - Add a filename to the staging area<br><br>
**E.g:** `git add index.html`<br><br>
* `git add -A` or `git add .` - Add all new and changed files to the staging area
### Commit changes
***
* `git commit -m "[message]"`<br /><br />
**E.g:** `git commit -m "Added some new code in index.html"`
### Branching & Merging
***
* `git branch` - List branches (the asterisk denotes the current branch)
* `git branch -a` - List all branches (local and remote)
* `git branch [branch_name]` - Create a new branch<br /><br />
**E.g:** `git branch development`<br/><br/>
* `git branch -d [branch_name]` - Delete a branch<br /><br/>
**E.g:** `git branch -d development`<br/><br/>
* `git checkout -b [branch_name]` - Create a new branch and switch to it<br/><br/>
**E.g:** `git checkout -b development`<br/><br/>
* `git checkout -b [branch_name] origin/[branch_name]` - Clone a remote branch and switch to it<br/><br/>
**E.g:** `git checkout -b development origin/master`<br/><br/>
* `git checkout [branch_name]` - Switch to a branch<br/><br/>
**E.g:** `git checkout development`<br/><br/>
* `git checkout -` - Switch to the branch last checked out<br/><br/>
* `git checkout -- [filename]` - Discard changes to a file<br/><br/>
**E.g:** `git checkout -- index.html`<br/><br/>
* `git merge [branch_name]` - Merge a branch into the active branch<br/><br/>
**E.g:** `git merge development`<br/><br/>
* `git merge [source_branch] [target_branch]` - Merge a branch into a target branch<br/><br/>
**E.g:** `git merge development master`<br/><br/>
* `git stash` - Stash changes in a dirty working directory
* `git stash clear` - Remove all stashed entries

