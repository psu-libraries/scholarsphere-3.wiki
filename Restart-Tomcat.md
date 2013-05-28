To restart tomcat: 

`sudo service tomcat restart`

If the restart fails look for existing pid and lock files

```
ps -ef | grep catalina
ll /var/run/tomcat.pid
ll /var/lock/subsys/tomcat
```

Remove files and restart