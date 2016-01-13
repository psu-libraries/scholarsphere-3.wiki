This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

### Merge release branch into master and tag
```
git checkout master
git merge release-2.5.0
git tag -a v2.5.0 -m "Tagging release 2.5.0"
git push
git push --tags
```

### Update SHARE config
```
vim /dlt/scholarsphere/config_production/scholarsphere/share_notify.yml
```
* host: https://osf.io
* token: production token

## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

### Restart resque on ssjobs1prod servers

```
ps -ax | grep resque | awk '{ print $1 }' | xargs kill -9
bundle exec resque-pool -E production --daemon start
```

### Push out all eligible documents to SHARE

`RAILS_ENV=production bundle exec rake share:files` 