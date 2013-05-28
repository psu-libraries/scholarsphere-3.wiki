On local machine (N.x is the current release e.g. 1.6)

1. `git checkout release-N.x`

1. `git pull origin release-N.x`

1. `git checkout master`

1. `git merge release-N.x`

1. run tests `rspec` `cucumber`

1. `git tag -a vN.x -m 'Tagging release N.x'`

1. `git push origin master`

1. `git push --tags`

Run the following steps on ss1 and ss2:

1. `sudo su - tomcat`

1. `cd scholarsphere/scholarsphere-staging`

1. `git fetch`

1. `git checkout master`

1. pull latest changes from master from origin: `git pull origin master`

1. (optional if changed) Update solr configs on ss1stage
  `cp solr_conf/conf/* /opt/heracles/solr/SSstagingSolr4/core1/conf/`
  `sudo service tomcat restart`

1. run the staging deploy script: `./script/deploy_staging.sh`