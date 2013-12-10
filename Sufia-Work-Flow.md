_Initial Draft_

# Once
1. git clone git@github.com:psu-stewardship/sufia.git
1. cd sufia
1. git remote add upstream git://github.com/projecthydra/sufia.git
1. git submodule init
1. git submodule update
1. rake jetty:config

## Before each update
1. git pull upstream master
  (Could we add a step here for pinning a Gemfile.lock)
1. bundle install
1. rake jetty:start (you can only have one jetty running so if scholarsphere is running jetty stop it there)
1. rake clean spec 
1. git push origin master
1. git checkout -b "my branch"
1. edit scholarsphere Gemfile to point to local sufia 
`gem 'sufia', :path => '../sufia'`

1. Make your changes
1. verify change in scholarsphere
1. rake spec (run a single test by using: RAILS_ROOT=spec/internal rspec test) (in sufia)
1. rspec ( in scholarsphere)
1. commit changes to branch and push to origin (git push origin SCM-xxxx)
1. on https://github.com/psu-stewardship/sufia send pull request 
1. wait for the pull request to be merged (or update Gemfile to point to psustewardship)
1. update scholarsphere gemfile to point to your new sufia release/ commit in curationexperts