## Syncing data from production

Note: Copying data from production can be done without stopping Redis, but for the final sync, Redis should be stopped.

1. From the server you wish to copy Redis data to, verify the location of the Redis directory
    grep --color var /etc/redis.conf
1. Change to that directory, verify that there is a file there named `dump.rdb`
    cd /var/lib/redis
1. Stop Redis, copy the data and restart
    service redis stop
    cp /scholarsphere/ssrepo1prod/redis/dump.rdb .
    service redis start
1. Login to Redis via `redis-cli` and check the number of keys
    > keys *

You should see at least 190,958 keys and some with names like "GenericFile:707957774:event"