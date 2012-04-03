<pre>
user@host:~/workspace/gamma$ cd jetty
user@host:~/workspace/gamma/jetty$ git clean -df
user@host:~/workspace/gamma/jetty$ git checkout .
user@host:~/workspace/gamma/jetty$ cd ..
user@host:~/workspace/gamma$ rake jetty:stop
user@host:~/workspace/gamma$ rake jetty:config
user@host:~/workspace/gamma$ rake jetty:start
</pre>

h2. restart rails server
<pre>
user@host:~/workspace/gamma$ rails server
</p>