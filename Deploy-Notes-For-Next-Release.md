## This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release 
**NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks.  This page is for one time steps for the next deployment.**  

### Steps Before CAP
1. 

### Steps After CAP

#### Steps for User Stats story #9305
1. Clear existing cached stats by deleting all rows in the `file_view_stats` and `file_download_stats` tables.
1. Run the rake task to cache the user stats.  (Or you could just wait until the nightly job runs, but in the mean time, every user will show 0 views and 0 downloads.)
  
  ```
  bundle exec rake sufia:stats:user_stats
  ```

##### Troubleshooting hints, story #9305

If there are any issues during deployment or while running the rake task to update the user stats:

* Confirm that `config.ga_host_map` and `config.hosts_vhosts_map` have the correct values for the environment (located in `config/application.rb`).

* Confirm that the deployed environment has the `config/analytics.yml` file, and that the values in that file are correct.

#### Steps for User Stats before GA #9557
1. `RAILS_ENV=production bundle exec rake scholarsphere:analytic:load[/dlt/users/cam156/ssprod_logfiles/ssprod_downloads.txt]`

#### Steps to audit the migration of data from Fedora 3 to Fedora 4
See [[Fedora 3 to Fedora 4 Migration]]


