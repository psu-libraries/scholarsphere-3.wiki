Run the following steps on ss1prod and ss2prod:

1. Login to production and get to the correct location
   ```
   sudo su - tomcat
   cd scholarsphere/scholarsphere-prod
   ```

1.  Checkout the release branch (which has been placed in master)
   ```
   git fetch
   git checkout master
   ```

1. pull latest changes from release from origin 
    
   `git pull origin master`

1. (optional if changed) Update solr configs on ss1prod
  ```
  cp solr_conf/conf/* /opt/heracles/solr/SSprodSolr4/core1/conf/
  sudo service tomcat restart
  ```

1. run the stagin deploy script 

   `./script/deploy_production.sh`

   **Note:** You may have to wait for resolrize before you data show in the system if the solr schema changed. `ps -ef |grep solr` should show you the job if it is running