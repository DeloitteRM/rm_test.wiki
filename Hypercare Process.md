# Hypercare process.

![Branch_strategy_hypercare_support.jpg](https://bitbucket.org/repo/8kkR97/images/3483831239-Branch_strategy_hypercare_support.jpg)

Dev process should be as follows:

1. develop fix in SuppDev
1. create `hotfix` branch from `master` branch
1. commit your change to that hotfix branch
1. create Pull Request to support branch (for deployment into suppDev org)
1. change ticket status to “Ready for Test release”
1. release manager does the review, approves and merges (deployes) your change into suppTest2, sets status on ticket to “ready for testing”
1. testers test
1. business tests and moves it to awaiting prod deployment approval
1. after it is approved it is moved to "ready for prod deployment"
1. developer creates **second Pull Request to master branch** 
1. release manager reviews , approves and merges (deploys) your change into master, sets status on ticket to “ready for testing in prod”

For detail on branching strategy please go to [Link](Branching strategy)