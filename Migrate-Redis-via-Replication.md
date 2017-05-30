# Syncing Data Between Source and Target Servers
This method of syncing data will cover the process of [replication](https://redis.io/topics/replication) which sets a master/slave relationship between source and target servers. For details on how to, instead, sync Redis data by copying the binary *.rdb file, see the "[Migrating Redis](https://github.com/psu-stewardship/scholarsphere/wiki/Migrating-Redis)" instructions on the Scholarsphere github wiki.

The Redis version being used for this set of instructions is 3.2.3. As of May, 30th 2017, this is the version that is being used on our (new) prod, stage, and qa environments.

# Instructions for setting up Redis
In order to replicate data from the source to the target server, a one line change must be made to the `redis.conf` file of the target server and the service must be restarted. To perform these changes, follow the step-by-step instructions below.

1. `ssh -p {port} {user}@{server}.{domain}.{extension}`
1. `sudo vim /etc/redis.conf`
1. Search for the line containing the text `# slaveof <masterip> <masterport>`
1. Place the following line below the line listed above: `slaveof {fqdn/ip} 6379` (where "fqdn/ip" is either the fqdn or ip address of the source server).
1. Restart the redis service: `sudo systemctl restart redis`
1. Finished! (replication seems to be nearly instantaneous)

# Confirming replication has been successful
There ar