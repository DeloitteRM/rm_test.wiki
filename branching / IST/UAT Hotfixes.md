[TOC]

# IST and UAT Hotfixing process #

![r10_ist_uat.PNG](https://bitbucket.org/repo/8kkR97/images/1743215765-r10_ist_uat.PNG)

### Hotfixing flow ###

1. new `hotfix/TKT-*` branch from `release/R10UAT` branch
    * manually - make release/R10UAT active, pull all changes and create new branch `hotfix/TKT-*`
    * gitflow - make sure you gitFlow master is set to `release/R10UAT`, click `gitflow->hotfix`, fill in `TKT-*` 
2. commit your hotfixing work
3. create pull request to `release/R10UAT` branch
4. Populate and check deployed to fields (sprint Dev)
4. fix conflicts if needed (make sure it validates correctly)
5. Set the ticket to `Ready for test release`
5. RM will pick that up based on correct status set, merge and CI will deploy into UAT org (currently `R10UAT`)
5. RM sets status to `Ready for testing`
5. after merge check deployment process (if everything was deployed) (in `R10UAT` org)

If you fail to do any of the setup needed i.e. status, deployment components, check deployed to - **RM will move the US back to in development.**

### If ticket is not fixed ###

If ticket is not fixed, you will checkout your branch again and repeat process from 2nd step above.

### After ticket is closed ###

6. ticket is closed, yay! ^-^