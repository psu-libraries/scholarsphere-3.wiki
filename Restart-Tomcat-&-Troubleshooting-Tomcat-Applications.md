To restart tomcat: 

`sudo service tomcat restart`

If the restart fails look for existing pid and lock files

```
ps -ef | grep catalina
ll /var/run/tomcat.pid
ll /var/lock/subsys/tomcat
```

Remove files and restart

```
sudo rm /var/run/tomcat.pid /var/lock/subsys/tomcat
sudo service tomcat restart
```

If solr still wil not restart because of a _org.apache.solr.common.SolrException: Index locked for write for core_

```
   cd /opt/heracles/solr
   find . -name \*lock
   sudo rm ./SSqaSolr4/collection1/data/index/write.lock
   sudo /etc/init.d/tomcat restart
```