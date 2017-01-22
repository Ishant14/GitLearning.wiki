Here first we are assuming that we have already checked some code in the master branch .

### create new branch on the local which is copy of master branch
     $ git checkout -b new_branch

,it will create a new branch with name "new_branch" in the local.

### Now add the files to staging area and commit to the new local branch .
       $ git add . 
       $ git commit -m "file added" 

### Till now the file has been added to the local new git branch , Now time is to push the local new branch to the remote.
       $ git push -u origin new_branch

### Now we have pushed our changes to the  remote new_branch, Time it to merge the new_branch to the master
      (on branch new_branch)$ git merge master  ---- git command to merge the master into the current (resolve any merge conflicts if there is any)
      $ git checkout master
      $ git merge new_branch

### Now push the local master to the remote master branch 
      $ git push -u origin master

This makes our flow complete for creating new branch and merging it to the master.
