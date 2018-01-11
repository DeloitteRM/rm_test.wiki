# User Story development process ##

![Branch_strategy_development.jpg](https://bitbucket.org/repo/8kkR97/images/2269987201-Branch_strategy_development.jpg)

### Working flow ###

For developing new story we are following this flow...

1. new branch `Feature/US-*` from `release/SIT` (set it as development branch in GitFlow)
2. commit your development work
3. update the US with **deployment components** and check **deployed to** sprint dev and populate **deployed by**
3. create pull request to `develop` branch
4. fix conflicts if needed 
5. check that PR is validated correctly - if not fix the branch or let Release Manager know (RM)
5. Set US `Deployment status` to `Awaiting CI deployment`
5. after merge check deployment process (if everything was deployed) (in `SprintCI` org)
5. RM will change `Deployment status` to `Deployed to CI`
6. try manual steps by yourself and confirm story is working (in `SprintCI` org)
7. create pull request to `release/SIT` branch
8. fix conflicts if needed
5. set the US `Deployment status` to `Awaiting Test deployment`
5. Release manager merges the PR (you dont have to chatter - we have report for all US with correct status)
9. Release manager will deploy your story
10. RM changes `Deployment status` to `Deployed to Test` and `Status` to `Ready for testing`
11. see if story is completely deployed (in `SprintTST2` org)

If you fail to do any of the setup needed i.e. status, deployment components, check deployed to - **RM wil move the US back to in development.**

### If ticket is raised ###

If ticket is raised against your story, you will checkout your original branch again and repeat process from 2nd step above.

### After ticket is closed / or story passed ###

10. create pull request to `release/UAT` branch
11. fix conflicts if needed
12. make sure the story is in **2.8 Sprint - Passed (Done)**
12. after merge ensure your story completely deployed
13. story is done, yay! ^-^