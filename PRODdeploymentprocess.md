#PROD deployment process

Proper process is to wait until the PR is validated by Jenkins means you are able to see (after clicking on passed builds on the right 2 of 2 passed):

![prod_passed.PNG](https://bitbucket.org/repo/8kkR97/images/3680160877-prod_passed.PNG)

Afterwards you are able to safely merge/deploy.

Then you have to make sure you don’t see skip or any failing build on branch history (i.e. master: [master commits](https://bitbucket.org/syngenta/syngenta-development/commits/branch/master)):

![failed_build.PNG](https://bitbucket.org/repo/8kkR97/images/1783844264-failed_build.PNG)

If this happens you have to:

1. reset branch to commit before the actual fail happend.
1. fix problems on your hotfix branch
2. recreate PR
3, merge new redone PR
4. redeploy