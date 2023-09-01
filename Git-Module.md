**Setting up ssh authentication to github (General Setup)**

* Generate ssh key on your local system
* Add the key to agent
* also add the public key to github account
* Add remote if you are initializing git locally, but if you are cloning remote repo then remote will automatically be added.




# **Assignment 1**

**Steps :**

1. Create a folder and do git init to initialize the dir.
2. Add remote repo to local repo using "git add remote" command.( If you clone the repo instead of "git init", you don't need to add remote as its already added.)
3. Create the files mentioned.
4. Stage with "git add <filename>" and commit with "git commit -m <message>" and push it to remote repo with "git push" commands.




# **Assignment 2**

**Steps :**

1. Create mentioned files in master branch.
2. Create 3 branches as metioned.
3. Create files in develop branch as mentioned.
4. Do not stage(git add) or commit(git commit), just stash it with "git stash" command.
5. Switch to feature branch, create files, stage and commit.
6. Switch to develop branch and unstash the previously stashed state of the branch with "git stash pop" command.




# **Assignment 3**

**Steps :**

1. Create branches as mentioned.
2. Create, stage and commit main.txt in main branch.
3. Create respective files in the respective branches as mentioned.
4. Push all these branches to github with "git push" command.
5. Delete the branch on local repo with "git branch -D <branchname>" command.
6. Delete the remote branch from terminal using "git push origin --delete <branch>".




# **Assignment 4**

**Steps :**

1. Create main.txt in main branch.
2. Create branches as mentioned.
3. Put respective file in respective branches.
4. Merge master with public1 and pulic2 as mentioned.
5. Update branch public1 and public2 with private with "git merge".
6. Merge master with private.
7. Merge private with all the other branches( can do git rebase to incorporate the changes made in master).




# **Assignment 5**

**Steps :**

Just follow the gitflow architecture where a sub branch from master acts as main branch for other banches like feature, hotfix, release. Everythings done in other branhces are first merged to develop branche(which act as primary branch for other branches). And then develop branch is merged to master. Only develop branch can interact with master and no other branches can directly connect with master/main.





# **Case Study 1**

**Steps :**

Here also follow the gitflow as mentioned in assignment 5.




# **Case Study 2**

**Steps :**

1. Do as mentioned in the problem statement.
2. To resolve the merge conflict, resolved the conflict manually using any text editor.
3. After you are done with the final changes, stage the changes and commit them.