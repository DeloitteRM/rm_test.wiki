# Overview #

## R10 Hypercare, P1 User Stories, Support Process ##
![hypercare.png](https://bitbucket.org/repo/8kkR97/images/532756261-hypercare.png)

### Flow ###
1. Create new branch from `master` branch
1. Commit your metadata/code which you developed on R10DEV sandbox (COE will use their dev box)
1. Update ticket/story deployment components
1. Create pull request to `release/R10UAT` and double check the delta
1. Fix conflicts if needed
    1. **If you had to fix conflicts or you've merged `release/R10UAT` branch into yours, contact RM before step 9.**
1. Set ticket/story to appropriate status
1. Ticket/Story gets successfully deployed
1. Testing in R10UAT org
    1. If issue/story is not fixed/complete start again from step 2. with additional changes
1. If issue/story is successfully tested
    1. Create PR directly to master if PR contains only metadata
    1. Create PR to master-staging if PR contains code **(if code is tested with more than 75% coverage, contact RM to get it deployed quickly)**
1. Set ticket/story to appropriate status
1. Ticket/Story gets successfully deployed
1. Testing in Production
    1. If failed testing, start again from step 2.
    1. If succeeded, ticket/story is closed

### Side Notes ###
1. Preferred way of communication with RM is via email (for traceability)

## Deployment to GlobalUAT ##
For deployment to GlobalUAT you need to follow this flow:

1. Create branch from `release/GlobalUAT`
2. Commit your code
3. Create PR for `release/GlobalUAT`
4. Get it deployed

##**Warning: Branches from r/GlobalUAT can't be deployed into R10UAT and Production**##