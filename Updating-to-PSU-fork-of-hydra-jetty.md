We have forked Project Hydra's hydra-jetty repo so that we can apply and test updates to Fedora and Solr. If you need to switch your jetty submodule within ScholarSphere, follow these steps. 

This document assumes you are using the bundled jetty and that **you can safely delete all items in your Fedora and Solr instances**.

## Team

**If the changes are already up on GitHub, follow these steps**:

1. Pull the latest code (to get the updated .gitmodules): `git pull`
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

## Instigator

**If you're the one initiating the change and pushing it up to GitHub for the rest of the team, follow these steps (NOTE: this isn't for making changes to the hydra-jetty repo itself; to do that you should have a separate checkout of hydra-jetty and you should follow the hydra-jetty instructions)**:

1. Edit the .gitmodules file within the root directory of the ScholarSphere repo to make sure it points at the Penn State fork of hydra-jetty, e.g., `git://github.com/psu-stewardship/scholarsphere.git`
1. Stop jetty: `rake jetty:stop`
1. Change into the jetty subdirectory: `cd jetty`
1. Delete all untracked files: `git clean -df`
1. Revert modified files: `git checkout .`
1. Make sure jetty is at the commit you want it to be at. If you need to update it to a later commit, run: `git pull` (*NOTE: Running `git submodule update` from the parent repo will NOT do this for you.*)
1. Change back into the scholarsphere workspace: `cd ..`
1. Initialize git submodules: `git submodule init`
1. Sync git submodules: `git submodule sync`
1. Add, commit, and push your changes (to .gitmodules and to jetty, shifting the commit ref the repo is pointing at): `git add .gitmodules jetty`, then `git commit -m "pins to latest version of Penn State fork of hydra-jetty"`, then `git push`
1. Update git submodules: `git submodule update`
1. Configure jetty: `rake jetty:config`
1. Start jetty: `rake jetty:start`
