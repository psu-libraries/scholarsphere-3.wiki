This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

Steps Before CAP

1. Upgrade solr
1. Update confing file from core1 to collection1
1. Upgrade Ruby
```
 cap production rbenv:update_ruby_build 
 cap production rbenv:setup
 cap production passenger:install
 cap production passenger:update_config
```


Steps After CAP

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