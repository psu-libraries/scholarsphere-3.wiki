The Hydra-Jetty environment that may be built in to development environments of Hydra projects is extraordinarily helpful, but sometimes it accumulates cruft.  Since it's a dev environment, it's often easier to wipe out all changes that have been made since it was initialized than to go through and delete bits selectively.  This is how to delete everything in the dev & test instances of Solr and Fedora that come with Hydra-Jetty.

<pre>
user@host:~/workspace/scholarsphere$ rake jetty:stop
user@host:~/workspace/scholarsphere$ cd jetty
user@host:~/workspace/scholarsphere/jetty$ git clean -df
user@host:~/workspace/scholarsphere/jetty$ git checkout .
user@host:~/workspace/scholarsphere/jetty$ cd ..
user@host:~/workspace/scholarsphere$ rake jetty:config
user@host:~/workspace/scholarsphere$ rake jetty:start
</pre>

## (Optional) Reset your Rails DB data
This assumes you want to wipe out all the Rails instance data in the RDBMS, and assumes you're working in the dev and test environments.  Tweak as necessary.
<pre>
user@host:~/workspace/scholarsphere$ rake db:drop
user@host:~/workspace/scholarsphere$ rake db:create
user@host:~/workspace/scholarsphere$ rake db:migrate
user@host:~/workspace/scholarsphere$ RAILS_ENV=test rake db:drop
user@host:~/workspace/scholarsphere$ RAILS_ENV=test rake db:create
user@host:~/workspace/scholarsphere$ RAILS_ENV=test rake db:migrate
</pre>

## Restart Rails HTTP server
<pre>
user@host:~/workspace/scholarsphere$ rails server
</pre>
