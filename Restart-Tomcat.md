To restart tomcat: 

`sudo service tomcat restart`

If the restart fails look for existing pid and lock files

```
ll /var/run/tomcat.pid
ll /var/lock/subsys/tomcat
```