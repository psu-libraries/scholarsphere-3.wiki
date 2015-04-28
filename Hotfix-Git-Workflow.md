Branching model for Hotfix based off: http://nvie.com/posts/a-successful-git-branching-model/

**Make sure to make hotfix changes are in a separate branch so they can be merged back into develop and master separately.**

## Prepare Branches

1. Pull latest into master: `git checkout master`, then `git pull origin master`

1. Branch from **master**, not from develop: `git checkout -b release-x.y.z master`

1. Make changes and test

## Prepare to Deploy

Merge your changes back into master and prepare to deploy them out to the servers.

1. `git fetch`

1. `git checkout master`

1. `git pull origin master`

1. `git merge release-x.y.z master`

1. `git tag -a vx.y.z -m 'Hotfix for release vx.y.z'`    
    You can find the version numbers: https://github.com/psu-stewardship/scholarsphere/releases

1. `git push origin master`

1. `git push --tags`

Test the deployment to staging... Have you changed the Data model?  Yes?  Go to Step 1  No? Go to Step 2

1.  Deploy during the maintenance window

   ```
   cap staging  deploy BRANCH_NAME=master
   ```

1. Do a rolling deploy when you are ready

  **Command must be run in sequence.  Do not run them at the same time**
   ```
   cap staging  deploy BRANCH_NAME=master --hosts ssjobs1staging.dlt.psu.edu
   cap staging  deploy BRANCH_NAME=master --hosts ss1staging.dlt.psu.edu
   cap staging  deploy BRANCH_NAME=master --hosts ss2staging.dlt.psu.edu
   ```

## Deploying

### Production

Have you changed the Data model?  Yes?  Go to Step 1  No? Go to Step 2

1.  Deploy during the maintenance window

   ```
   cap production  deploy BRANCH_NAME=master
   ```

1. Do a rolling deploy when you are ready

  **Command must be run in sequence.  Do not run them at the same time**
   ```
   cap production  deploy BRANCH_NAME=master --hosts ssjobs1prod.dlt.psu.edu
   cap production  deploy BRANCH_NAME=master --hosts ss1prod.dlt.psu.edu
   cap production  deploy BRANCH_NAME=master --hosts ss2prod.dlt.psu.edu
   ```

### Staging

Have you changed the Data model?  Yes?  Go to Step 1  No? Go to Step 2

1. `cap production  deploy BRANCH_NAME=master`

1. Do a rolling deploy when you are ready

  **Command must be run in sequence.  Do not run them at the same time**
   ```
   cap staging deploy BRANCH_NAME=master --hosts ssjobs1stage.dlt.psu.edu
   cap staging deploy BRANCH_NAME=master --hosts ss1stage.dlt.psu.edu
   cap staging deploy BRANCH_NAME=master --hosts ss2stage.dlt.psu.edu
   ```

## Post-Deploy Cleanup

Include the bugfix in develop

1. `git fetch`

1. `git checkout develop`

1. `git pull origin develop`

1. `git merge release-x.y.z master`

Now the hotfix branch can be deleted

1. `git branch -D release-x.y.z master`

1. `git push origin :release-x.y.z master`