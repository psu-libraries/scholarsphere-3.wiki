 Update solr configs
  ```
  cp solr_conf/conf/* /opt/heracles/solr/SSprodSolr4/core1/conf/
  sudo service tomcat restart
  ```
   **Note:** You may have to wait for resolrize before you data show in the system if the solr schema changed. `ps -ef |grep solr` should show you the job if it is running