#Conflict resolution – Manual editing#

![Conflict.png](https://bitbucket.org/repo/8kkR97/images/2380051866-Conflict.png)

If you merge your conflicting target branch into your branch and open file manually, you’ll see something like this in the file. This is conflict which is part of file GIT couldn’t decide what to apply.
 
Given image above you can see that GIT is not sure what it should do. You have part from target branch (in this case again from support) and other part from your source (hotfix branch).
> You can also see, instead of source and destination, labels like HEAD and commit hash. HEAD is your local.

So, you have to tell GIT what it should do to resolve this conflict. If it should use your change or target change OR if it’s wrong assumption and it’s like something else. You can see that you have one field permission on place where it was deleted in your source (Which can be also on origin of your branch!!! Meaning it came from Master).