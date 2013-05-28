Run the following steps on ss1prod and ss2prod:

1. `sudo su - tomcat`

1. `cd scholarsphere/scholarsphere-prod`

1. `git fetch`

1. `git checkout release-#`

1. pull latest changes from release from origin 
    * git pull origin release-#

1. (optional if changed) Update solr configs
  `cp solr_conf/conf/* /opt/heracles/solr/SSstagingSolr4/core1/conf/`
  `sudo service tomcat restart`

1. run the stagin deploy script 
    * ./script/deploy_staging.sh