# git reset : 

undo any commit that created in our local ( --mixed)

```git reset Head~1``` - this means remove the last commit
 
```git reset ---mixed``` (git reset) : remove the commit ; but file changes not removed.

```git reset --hard```  : commit removed ; file changes also be removed in local.

example : [ git reset --hard head~1 ]

```git reset --soft``` : remove the commit ; files changes will go to staging area.

[Unstage :- ```git restore --staged file``` : to Unstage (to que)] 
then again commit the other file and push.

[Remove from stage :- or we can use : git rm --cached file]
***

# git cherry-pick

git cherry-pick : take the certain commit from any other branch to which ever the branch you required.

if we don't want the cherry-pick req : ```git cherry-pick --abort```

commands 👍  ``` git cherry-pick commit_id ```
            | ``` git cherry-pick --abort commit_id ```

***

## git rm --cached file

git rm --cached file : for removing files from stage area

cmd : ``` git rm --cached file_name ```

***


## git diff

 git diff - check the changes b/w 2 commits ( red - removed ; green - added )

also used to check the diff in files : git diff file_name

***

# git stash

rarely use this cmd : ```git stash ``` 
                      ```git stash apply```

if we are creating a branch and don't want the local copy changes , 
only need the master copies , 
do - ```git stash ```
   -``` git checkout -b new_branch```
all current changes in local go to a index state WIP

if we need that change again in do - git stash apply
[ `i done some changes` (all changes will be there in some temporary cache-index state),
 `i don't want now, i will requires it later `:

__ these kind of situation git stash come to picture_]

