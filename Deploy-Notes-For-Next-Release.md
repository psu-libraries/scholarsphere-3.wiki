This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

### Merge release branch into master and tag
```
git checkout master
git merge release-2.7.0
git tag -a v2.7.0 -m "Tagging release 2.7.0"
git push
git push --tags
```
### Add arkivo tokens to existing users

    ssh ss1prod
    sudo su - deploy

`RAILS_ENV=production bundle exec rake sufia:user:tokens`

## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

### Verify

```
ps -ef | grep [resque, apache, passenger]
```

Check the fifth column of the output for the time the processes started.

```
ls -l ~/scholarsphere/current/public/robots.txt
```

It should link to the proper file and have the right content.

### Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer