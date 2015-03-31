## This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release 
**NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks.  This page is for one time steps for the next deployment.**  

### Steps Before CAP
1. 

### Steps After CAP
1. 

### Preparing for the monster release
1. Add Fedora 4 & Solr to Production  (Can be done prior to Saturday?)
1. Run any pre-migration tasks (make sure all the batches are present & others?)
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
1. Test
