The Hydra-Jetty environment that may be built in to development environments of Hydra projects is extraordinarily helpful, but sometimes it accumulates cruft.  Since it's a dev environment, it's often easier to wipe out all changes that have been made since it was initialized than to go through and delete bits selectively.  This is how to delete everything in the dev & test instances of Solr and Fedora that come with Hydra-Jetty.

<pre>
user@host:~/workspace/gamma$ rake jetty:stop
user@host:~/workspace/gamma$ cd jetty
user@host:~/workspace/gamma/jetty$ git clean -df
user@host:~/workspace/gamma/jetty$ git checkout .
user@host:~/workspace/gamma/jetty$ cd ..
user@host:~/workspace/gamma$ rake jetty:config
user@host:~/workspace/gamma$ rake jetty:start
</pre>

## Restart Rails HTTP server
<pre>
user@host:~/workspace/gamma$ rails server
</pre>