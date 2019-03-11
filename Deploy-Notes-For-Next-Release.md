This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

1. on each machine (web1, web2, jobs) run `cap rbenv:install_bundler` as the deploy user
1. Add admin_group to the config files
  
## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

## Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer
