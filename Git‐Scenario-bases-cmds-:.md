### If you made some changes in your code and you need to push this into some other repos : 

```git remote -v```

take the repo and copy the (https-link)

```git remote add origin1 (https-link)``` [ creating 1 more alias : origin1 ]

```git remote -v``` [ now you can see 2 aliases there]

```git push --set-upstream origin1 branch_name```

if its not working give -f :

```git push --set-upstream origin1 branch_name -f```

***

we given commit , but commit is wrong and need to change : 

```git commit --amend``` >> open vi editor and you can change [only for latest]

then forcefully push >> ```git push -f```

***
> Notes : whenever we checkout - then only create a new local branch } conditions : already remote branches are exists there.

***
Pull :  download all the changes from remote and merges to local >> ```git pull```

