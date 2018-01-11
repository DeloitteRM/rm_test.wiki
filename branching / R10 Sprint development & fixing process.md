# User Story development process ##

![r10_dev_process.PNG](https://bitbucket.org/repo/8kkR97/images/2335021160-r10_dev_process.PNG)

### Working flow ###

For developing new story we are following this flow...

1. new branch `Feature/US-*` from `Develop` 
2. commit your development work
3. update the US with **deployment components** and check **deployed to** sprint dev and populate **deployed by**
3. create pull request to `develop` branch
8. fix conflicts if needed
5. set the US `Status` to `2.1.1 - Ready for Test release`
5. Release manager merges the PR (you dont have to chatter - we have report for all US with correct status)
9. Release manager will deploy your story
10. RM changes `Status` to `Ready for testing`
11. see if story is completely deployed (in `R10test` org)

If you fail to do any of the setup needed i.e. status, deployment components, check deployed to - **RM wil move the US back to in development.**

### If ticket is raised ###

If ticket is raised against your story, you will checkout your original branch again and repeat process from 2nd step above.

### After ticket is closed / or story passed ###

10. create pull request to `release/R10UAT` branch
11. fix conflicts if needed
12. make sure the story is in **2.8 Sprint - Passed (Done)**
12. after merge ensure your story completely deployed
13. story is done, yay! ^-^