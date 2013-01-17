As of commit b1fa910f4 (2012-05-31), ScholarSphere now runs on Fedora 3.4.2 and Solr 3.5.0.  We have forked Project Hydra's hydra-jetty repo and updated it to use these versions of Fedora and Solr, and an updated version of Jetty as well.  If you've pulled code on or after 2012-05-31, you'll want to follow these steps to update the bundled jetty.  

This document assumes you are using the bundled jetty and that **you can safely delete all items in your Fedora and Solr instances**.

1. Check .gitmodules to make sure it points to psu.  change url to git://github.com/psu-stewardship/scholarsphere.git
1. Pull the latest code: `git pull`
1. Stop jetty: `rake jetty:stop`
1. Change into the jetty subdirectory: `cd jetty`
1. Delete all untracked files: `git clean -df`
1. Revert modified files: `git checkout .`
1. Change back into the scholarsphere workspace: `cd ..`
1. Initialize git submodules: `git submodule init`
1. Sync git submodules: `git submodule sync`
1. Update git submodules: `git submodule update`
1. Configure jetty: `rake jetty:config`
1. Start jetty: `rake jetty:start`



