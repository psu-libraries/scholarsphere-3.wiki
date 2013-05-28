Run the following steps on ss1prod and ss2prod:

1. Login to production and get to the correct location
   ```
   sudo su - tomcat
   cd scholarsphere/scholarsphere-prod
   ```

1.  Checkout the release branch
   ```
   git fetch
   git checkout release-#
   ```

1. pull latest changes from release from origin 
    
   `git pull origin release-#`

1. (optional if changed) Update solr configs on ss1prod
  ```
  cp solr_conf/conf/* /opt/heracles/solr/SSprodSolr4/core2/conf/
  sudo service tomcat restart
  ```

1. run the stagin deploy script 

   `./script/deploy_production.sh`