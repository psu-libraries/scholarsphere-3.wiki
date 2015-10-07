This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

1. Note new files

   ```
     ssrepo1prod:8080/SSproductionSolr4F4/core1/select?q=*:*&rows=25000&fl=id&wt=csv&indent=true&sort=id+asc
      copy all and store in prod-sort3.csv file
     diff prod-sort3.csv stage-sort2.csv
   ```

1. Note Featured Works
  ```
     https://scholarsphere.psu.edu/files/x346f349p
     https://scholarsphere.psu.edu/files/x346f0157
     https://scholarsphere.psu.edu/files/x346f3449  
     https://scholarsphere.psu.edu/files/x346dz59x
     https://scholarsphere.psu.edu/files/x346f032w
  ```

1. Upgrade solr
1. Update config file from core1 to collection1
1. Upgrade Ruby

  ```
   cap production rbenv:update_ruby_build 
   cap production passenger:install
   cap production passenger:update_config
  ```

## CAP

1. cap production deploy BRANCH_NAME=master

## Steps After CAP

1. If CAP gives this error: https://gist.github.com/cam156/faeb0dea921d0cc1af49 then on ss1prod & ss2prod

   ```
      sudo su - deploy
      cd scholarsphere/current
      touch tmp/restart.txt
   ```

1. Restart tomcat to pick up new configuration
   ```
     ssh ssrepo1prod
     
   ```

1. Re index new files
   ```
     ids = [ from step 1 before]
     ids.each { |id| GenericFile.find(id).update_index }
   ```