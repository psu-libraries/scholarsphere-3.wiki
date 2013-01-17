We have forked Project Hydra's hydra-jetty repo so that we can apply and test updates to Fedora and Solr. If you need to switch your jetty submodule within ScholarSphere, follow these steps. 

This document assumes you are using the bundled jetty and that **you can safely delete all items in your Fedora and Solr instances**.

1. Pull the latest code: `git pull`
1. Check .gitmodules to make sure it points at the Penn State fork of hydra-jetty.  (If it doesn't, change the URL to `git://github.com/psu-stewardship/scholarsphere.git`.)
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
