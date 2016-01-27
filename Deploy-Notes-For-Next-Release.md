This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

### Merge release branch into master and tag
```
git checkout master
git merge release-2.5.2
git tag -a v2.5.0 -m "Tagging release 2.5.2"
git push
git push --tags
```

### Update Ruby

Ensure that ~/.rbenv is pointing to master:

    ssh [ss1prod, ss2prod, ssjobs1prod]
    sudo su - deploy
    cd .rbenv
    git checkout master
    git pull

`bundle exec cap production rbenv:install_ruby`

### Update Linked Files

robots.txt is now a shared config file and should be linked accordingly:

    [ss1prod, ss2prod, ssjobs1prod]
    sudo su - deploy
    cd ~/scholarsphere/shared/public
    ln -s /dlt/scholarsphere/shared_production/public/robots.txt 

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