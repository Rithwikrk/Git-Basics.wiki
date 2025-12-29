Welcome to the Git-Basics wiki!

# Git Branching :

- To create a new-branch

``` 
>> git checkout -b (branch_name)
```
Note : Branch name should be meaningful - ``` example : feature/user_add , add/forgot_passwd , fix/credential_issue```

- Local branch details : 
```
>> git branch
```
- Remote and local branch details : 
```
>> git branch -a
```
- Switching to another branch : 
```
>>> git checkout branch_name
```

- Q) How to download Big Repos in short time ?
---> don't include all branches - only download main branch
``` 
>> git clone -b master --single-branch (https-link)
```

- Q) What are the activities considered to reduce time ?

  how long download take : ```>> time```
```
  >> time git clone -b master --single-branch (https-link)
```

***
 Faster clone with no history
(only latest commit with all history will ignored) :

``` >> time git clone -b master --single-branch --depth 1 (https link) ``` 

(it will show only 1 commit)

```remove files : >> rm -rf file```

### Branch-deletion : 

- delete branch in local repo  :
```
 >> git branch -D(-d also fine) branch_name
```
- delete remote branch :
```
 >> git push origin --delete branch_name
```
- delete both local& remote branch : 
```
>> git branch -d branch_name 
>> git push origin --delete branch_name
```
- if we changes some files and given git add. we need to undo the changes : ```>> git checkout file_name```
-------------------------------------------

# Basic Git-commands : 

``` 
1: >>> git status
```
```
2: >>> git add file_name 
>>> git add . 
```
```
3 : >>> git commit -m "commit_message"  
>>> git commit --amend | git commit --amend --no-edit 
```
```
4: >>> git push
```
- If local branch need to push to remote : 
```
>>> git push --set-upstream origin branch_name
```
where origin is alias --> we can check in ``` git remote -v ```

- If ```git commit --amend``` is using then use : ``` git push -f ```

- To check remote connections : ``` git remote -v ```

##### To check logs : ```git log ```
- shorter log / in one-line : 
``` 
git log --oneline
```
----------------------------------------------

## Q & A Session : 

1. Q) how to check the last 10 commits : 

> --> ``` git log --oneline | head ``` 

2. Q) Why do we want branch ? what's the use of this ? 

> --> I have a master-copy (of working code) & i don't want to disturb the master copy.
    So I'm taking the copy - that means i will create new-branch & work with that branch.

3. Q) What's the procedure to merge to the master-branch ?

> --> use ``` git pull ```

- How to use pull request and what's the procedure to follow in organization :

1. open pull-request ( from the ``` >>> git push --set-upstream origin branch_name ``` command prompt)
2. give proper title, Descriptions
3. create pull request
4. take the copy of link & share it to the teams for the approval for the merge.
5. we can assign to some-one also --> settings --> collaborator
open pull request - reply to the comment and recheck and resolve the conversation.
#### Note > once merged we can revert , revert will create another branch that's all.


4. Q) What are the branching strategy you used ?

--> #### Branching strategy : 
- we used to have a default branch : main
- if we want to do a development feature : we used to do new branch - feature-branch (example : ticket-id/feature)
- multiple developers add their own branches.
- once its done they will create pull request and once the review and every thing is crystal cleared then it merged into main branch.

- after dev team test then create pull req to main branch.
- there were other departments like - QA, Prod
- and so many pull requests are coming from dev - then i will merge this req to main. 
- if they need to test then create new branch called ```release``` and sent it to QA, Prod
- release branch sent to QA and Prod 
- if they got some issue - again create a sub-branch of release called ```hot fix``` - after issue resolve it will merge into release branch.
- and ```release``` merge into ```main```.




[more_about_branching](https://github.com/Rithwikrk/devops2025/blob/main/git-branching%20%26%20git-pull.txt)
