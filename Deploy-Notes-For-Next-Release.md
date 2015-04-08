## Tasks prior to production deployment
1. Justin: will sync data to QA & Staging (complete)
1. Adam: Run Migration on QA (complete)
1. Mike T., Josh, Hector, Carolyn: Testing QA (complete)
1. Mike T., Josh, Hector, Carolyn, Adam: Bug Fixes
1. Carolyn: Tuesday - Release Notification on Production
1. Carolyn: User email list (complete)
1. Adam & Justin: Staging migration and process documentation
1. Carolyn: its alert
1. Justin: Open firewall so qa is available to stage & prod (repos)
1. Carolyn: Add migration banner into release branch of master

## Production Deployment Schedule

**Friday, April 10th at 8PM**

1. Shut the connection down with rack-maintenance on ss1prod & ss2prod
    
    ```
    su - deploy
    cd scholarsphere/current
    echo "Migration in progress" >public/maintenance.html
    touch tmp/restart.txt
    ```
1. Run Batch fix rake task
   
   ```
   RAILS_ENV=production bundle exec rake pre_migrate:list_missing_batches[true]
   RAILS_ENV=production bundle exec rake pre_migrate:create_missing_batches
   ``` 
1. Remove any empty batches and verify
   
   ```
   RAILS_ENV=production bundle exec rake sufia:empty_batches[remove]
   RAILS_ENV=production bundle exec rake sufia:empty_batches
   ```
1. Synchronize ssrepo1qa with production data

    [sync instructions](https://psu.box.com/s/89rhzu9bcs5mt5gep81qe2p8p36wm7hj)
     
1. Upgrade code using Capistrano
    
    ```
    cap production deploy BRANCH_NAME=master
    ``` 
1. Update configuration files to point to the new Fedora and solr
* use information from our [documentation](https://sites.psu.edu/dltdocs/?p=2264)
* edit `config/fedora3.yml`, `config/fedora.yml`, `config/solr.yml`
1. Migrate data from fedora3 to fedora4

   ```
   bundle exec rake fedora:migrate:reset RAILS_ENV=production
   time bundle exec rake scholarsphere:migrate:repository RAILS_ENV=production &
   ```
1. Verify migration is running

   ```
   cd scholarsphere/current
   ls migration_report
   ```

**Saturday, April 10th at 8AM**

1. Migration Status Meeting
1. Run migration validation

   ```
   cd scholarsphere/current

   # Gather Fedora 3 information
   RAILS_ENV=production bundle exec rake premigrate:f3_audit["current/config/fedora3.yml"]

   # Compares against Fedora 4 information
   RAILS_ENV=production bundle exec rake aftermigrate:f4_audit

   # Get list of objects not imported correctly. 
   # Get the values for XXX, YYY, and ZZZ from config/database.yml under the production
   #     XXX is the username
   #     YYY is the host
   #     ZZZ is the database
   # MySQL will ask you for the password 
   cat config/database.yml
   mysql -uXXX -p -hYYY -e"select * from migrate_audits where status != 'OK'" ZZZ

   ``` 
1. Test

    ```
    TODO: Assign scripts to testers    
    ```
1. remove migration banner

    ```
    rm app/views/_masthead.html.erb
    ```

## Other Instructions

This section documents the steps beyond `cap production deploy BRANCH_NAME=master` for the next release.
 
**NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks.  This page is for one time steps for the next deployment.**  

### Steps Before CAP
1. 

### Steps After CAP
1. 

### Task from Service Now
1. Turn off the App Servers on ss1prod and ss2prod (will leave on for now to display upgrade message)
1. Run Batch fix rake task 
1. Turn on Fedora 4 and a second Solr on ssrepo1prod & Turn off Fedora 3 and Solr for Fedora 3
1. Upgrade code using Capistrano
1. Update configuration files to point to the new Fedora and solr
1. Migrate data from fedora3 to fedora4
1. run migration validation
1. Turn on App servers on ss1prod & ss2prod
