#Source tree setup

[TOC]

##Deployment issues

Only unresolved issue we are facing currenlty:
![unknown.PNG](https://bitbucket.org/repo/8kkR97/images/1979358846-unknown.PNG)

## Source tree known issues

### Source tree Lock file

Issue:
![ource_tree_error.png](https://bitbucket.org/repo/8kkR97/images/3114355443-ource_tree_error.png)

```
Resolution:

`You are too fast for your source tree. That file is lock file created by source tree to prevent you from working before it finishes actual work.

Just wait and retry or close source tree and go to hard drive folder and delete that file yourself.`
```

### Git flow init issue

Issue:
![git_init_issue.jpg](https://bitbucket.org/repo/8kkR97/images/2096904241-git_init_issue.jpg)

```
Fix the problem by:

1. close SourceTree
1. go to `.git` folder
2. find config file
3. open the file
4. delete whole section starting `[gitflow "branch"]` and `[gitflow "prefix"]`
5. go back to source tree and click git flow - It will ask you to initialise Gitflow again
6. fixed
```


### Unmerged files

![unmerged files.jpg](https://bitbucket.org/repo/8kkR97/images/1146280598-unmerged%20files.jpg)


### Wrong capital case in branch name i.e. "Feature/US-123456"

You can fix this very easily:

1. close source tree
2. get to source tree folder into `.git -> refs -> heads`
3. find folder with wrong case in name `Feature` and rename to `feature`
4. restart source tree


### An unexpected error occurred. Please include this ErrorId if you contact support: 2121353602-6481 (1780741792) (line 927, column 13)

Example:

`1.  objects/SPProfile__c.object (SPProfile__c.Divider__c) -- Error: An unexpected error occurred. Please include this ErrorId if you contact support: 2121353602-6481 (1780741792) (line 927, column 13)`

Could be one of following:

1. This is when the target field if different field type from our, i.e. `picklist (src) -> number (target org)`


### Error: Field CP_Situation_des_Ventes_du_Compte_Q_CA__c does not exist. Check spelling. (line 4353, column 10)

Doesnt have to be the field itself. In one of our deployments the field was correct but the field in formula was missing in target org.