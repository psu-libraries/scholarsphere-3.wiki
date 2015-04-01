## Tasks prior to production deployment
1. Justin: will sync data to QA & Staging
1. Adam: Run Migration on QA
1. Mike T., Josh, Hector, Carolyn: Testing QA
1. Mike T., Josh, Hector, Carolyn, Adam: Bug Fixes
1. Carolyn: Monday - Release Notification on Production
1. Carolyn: User email list
1. Adam & Justin: Staging migration and process documentation
1. Carolyn: its alert
1. Justin: Turn on Fedora 4 and a second Solr on ssrepo1prod

## staging - Testing starting on Thursday
Connect to lias for Adam
Follow all steps below for production



## production - Starts @8pm Friday April 10th
1. 8pm shut the connection down via lias IPs only
1. 8pm Run Batch fix rake task 
1. Upgrade code using Capistrano
1. Update configuration files to point to the new Fedora and solr
1. Migrate data from fedora3 to fedora4
1. 9am run migration validation
1. Test
1. Open IPs ~ 12





## This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release 
**NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks.  This page is for one time steps for the next deployment.**  

### Steps Before CAP
1. 

### Steps After CAP
1. 

### Preparing for the monster release
1. Add Fedora 4 & Solr to Production  (Can be done prior to Saturday?)
1. Run any pre-migration tasks (make sure all the batches are present & others?)
  * delete any empty batches: `rake sufia:empty_batches[remove]`
  * create any missing batches: `rake premigrate:create_missing_batches`
  * verify: `rake premigrate:list_missing_batches[verbose]`
1. Upgrade the code base (Install the latest code, will need to upgrade rails too & possibly passenger)
1. Run the migration of data, see [[Fedora 3 to Fedora 4 Migration]]
1. Evaluate the results of the migration (hand jam any issues :)
1. Test test test...

### Task from Service Now
1. Turn off the App Servers on ss1prod and ss2prod
1. Run Batch fix rake task 
1. Turn on Fedora 4 and a second Solr on ssrepo1prod
1. Upgrade code using Capistrano
1. Update configuration files to point to the new Fedora and solr
1. Migrate data from fedora3 to fedora4
1. run migration validation
1. Turn on App servers on ss1prod & ss2prod
