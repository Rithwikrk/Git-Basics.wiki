Welcome to the Git-Basics wiki!

# Git Branching 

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

[more_about_branching](https://github.com/Rithwikrk/devops2025/blob/main/git-branching%20%26%20git-pull.txt)
