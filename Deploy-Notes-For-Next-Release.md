This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

1. Set up the config to match what the new deploy need on one machine (ss1prod)

   ```
     cp /dlt/scholarsphere/config_production/scholarsphere/secret_token.rb /dlt/scholarsphere/config_production/scholarsphere/initializers/
     cp /dlt/scholarsphere/config_production/scholarsphere/sufia-secret.rb /dlt/scholarsphere/config_production/scholarsphere/initializers/
   ```

1. Set up the shared directory on each machine ss1prod, ss2prod, ssjobs1prod

   ```
     cd /opt/heracles/deploy/scholarsphere/shared
     ln -s /dlt/scholarsphere/config_production/scholarsphere config
     cd public
     ln -s /dlt/scholarsphere/shared_production/public/sitemap.xml sitemap.xml     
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

