## Tasks prior to production deployment
1. Justin: will sync data to QA & Staging (complete)
1. Adam: Run Migration on QA (complete)
1. Mike T., Josh, Hector, Carolyn: Testing QA (complete)
1. Mike T., Josh, Hector, Carolyn, Adam: Bug Fixes (complete)
1. Carolyn: Tuesday - Release Notification on Production (complete)
1. Carolyn: User email list (complete)
1. Adam & Justin: Staging migration and process documentation  (complete)
1. Carolyn: its alert (complete)
1. Justin: Open firewall so qa is available to stage & prod (repos) (complete)
1. Carolyn: Add migration banner into release branch of master  (complete)

## Production Deployment Schedule

**Friday, April 10th at 8PM**

1. **Carolyn - 8:00 - 8:10** Shut the connection down with rack-maintenance on ss1prod & ss2prod
    
    ```
    su - deploy
    cd scholarsphere/current
    echo "ScholarSphere is being upgraded and will be back on by Monday April 13th at 7am. Please come back then!" >public/maintenance.html
    touch tmp/restart.txt
    ```
1. **Adam - 8:00** (inline with rack maintenance on jobs servers) Remove any empty batches (optional)

   ```
   ssh ss1prod
   sudo su - deploy
   cd scholarsphere/current
   bundle exec rails c production
   ```

   ``` ruby
   Batch.all.each do |batch|
      if batch.generic_files.empty?
        puts "removing #{batch.id}"
        batch.destroy
      end
    end
   ```

1. **Adam - 8:10 - 8:25** Run Batch fix rake task
   
   ```
   ssh ss1prod
   sudo su - deploy
   cd scholarsphere/current
   RAILS_ENV=production bundle exec rake pre_migrate:list_missing_batches[true]
   RAILS_ENV=production bundle exec rake pre_migrate:create_missing_batches
   ``` 
1. **Justin - 8:25 - 9:25** Synchronize ssrepo1qa with production data

    [sync instructions](https://psu.box.com/s/89rhzu9bcs5mt5gep81qe2p8p36wm7hj)
     
1. **Adam - 8:25 - 8:40** Update configuration files to point to the new Fedora and solr
   * use information from our [documentation](https://sites.psu.edu/dltdocs/?p=2264)
   * edit `config/fedora3.yml`, `config/fedora.yml`, `config/solr.yml`
   * symlink blacklight.yml
   ```
   ssh ss1prod
   sudo su - deploy
   cd  /dlt/scholarsphere/config_production/scholarsphere
   rm blacklight.yml
   ln -s solr.yml blacklight.yml
   ```
1. **Adam - 9:25 - 9:45** Upgrade code using Capistrano
    
    ```
    cap production deploy BRANCH_NAME=master
    ``` 
1. **Adam - 9:45** Shut the connection down with rack-maintenance on ss1prod & ss2prod
    
    ```
    su - deploy
    cd scholarsphere/current
    echo "ScholarSphere is being upgraded and will be back on by Monday April 13th at 7am. Please come back then!" >public/maintenance.html
    touch tmp/restart.txt
    ```
1. **Carolyn - 9:45** Shut down resque on ssjob1prdo

   ```
   service resque_pool stop
   ````

1. **Adam - 9:55 - 10:05** Migrate one object to test the setup
   
   ```
   ssh ssjobs1prod
   sudo su - deploy
   cd scholarsphere/current
   RAILS_ENV=production bundle exec rake fedora:migrate:reset
   RAILS_ENV=production bundle exec rake scholarsphere:migrate:object[scholarsphere:x346d6982]
   ```
1. **Adam - 10:05 - 10:10** Verify `x346d6982` is in the production Solr and Fedora instances
1. **Adam - 10:10pm - Saturday 1:30pm** Migrate all data from Fedora 3 to Fedora 4

   ```
   ssh ssjobs1prod
   sudo su - deploy
   cd scholarsphere/current
   bundle exec rake fedora:migrate:reset RAILS_ENV=production
   ./script/migrate.sh &> out &
   ```
1. **Adam - 10:15** After ~5 minutes, verify migration is running

   ```
   cd scholarsphere/current
   ls migration_report
   ```
1. :zzz: 

**Saturday, April 10th at 8AM**

1. **8:00-8:15** Migration Status Meeting
1. **Hector - 1:30-1:50** Run migration validation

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
1. **Adam - 1:50-2:00** Turn off rack maintenance on ss1prod and ss2prod
  
   ```
     su - deploy
    cd scholarsphere/current
    rm public/maintenance.html
    touch tmp/restart.txt
    ```
1. **2:00-4:00** Test

   1. Dan
       1. https://scm.dlt.psu.edu/issues/3830
       1. https://scm.dlt.psu.edu/issues/3794
       1. https://scm.dlt.psu.edu/issues/3725

   1. Mike T.
      
      1. https://scm.dlt.psu.edu/issues/9405
      1. [https://scm.dlt.psu.edu/issues/3728](https://scm.dlt.psu.edu/issues/3728)
      1. [https://scm.dlt.psu.edu/issues/3987](https://scm.dlt.psu.edu/issues/3987)
      1. [https://scm.dlt.psu.edu/issues/3726](https://scm.dlt.psu.edu/issues/3726)

   1. Hector
      1. https://scm.dlt.psu.edu/issues/9368
      1. https://scm.dlt.psu.edu/issues/3791
      1. https://scm.dlt.psu.edu/issues/3724
      1. https://scm.dlt.psu.edu/issues/9356

   1. Adam
      1. https://scm.dlt.psu.edu/issues/9355
      1. https://scm.dlt.psu.edu/issues/9323
      1. https://scm.dlt.psu.edu/issues/3723
      1. https://scm.dlt.psu.edu/issues/3729

   1. Carolyn
      1. [https://scm.dlt.psu.edu/issues/9251](https://scm.dlt.psu.edu/issues/9251) 
      1. https://scm.dlt.psu.edu/issues/3727
      1. https://scm.dlt.psu.edu/issues/3831

1. Adam - remove migration banner

    ```
    rm app/views/_masthead.html.erb
    touch tmp/restart.txt
    ```
1. Last step

    ```
    team.each do |dev| 
      dev << :beers: 
    end
    ```
    :tada: 

