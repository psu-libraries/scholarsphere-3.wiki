This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP


## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

reindex aliases
```
RAILS_ENV=production bundle exec rails c
> Alias.all.each(&:updaye_index) #todo verify this
```

### Verify

### Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer
