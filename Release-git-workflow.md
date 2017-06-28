## At Least 1 day before deployment
### Create the Release Branch

Once all commits have been pushed to develop, and Travis is green, create the release branch from develop:
```
git checkout develop
git pull origin develop
git checkout -b release-<version #> develop
git push origin -u release-<version #>
rspec
```

### Deploy to stage and Test!

Deploy the release the stage server and test using the [[Testing Scripts]].

```
cap stage_new deploy BRANCH_NAME=release-<version #>
```

### Merge Release Branch into Master, and Tag

Assuming you don't have the master branch locally, you'll need to get that branch from the repository, which we assume is 'origin' if that is not the case then substitute 'origin' with the name of your repository. If you aren't sure of your repository name you can run `git remote -v` inside a git repo to see the names of your remote repositories.

```
git checkout master
git pull origin master
git merge rel-<version #> --no-ff
rspec
git tag -a -m "Tagging release <version #>" v<version #>
git push origin master
git push origin --tags
```
## On the day of deployment during the maintenance window
### Deploy to production:

`cap prod_new deploy BRANCH_NAME=master`

Run through the [sanity checks](https://github.com/psu-stewardship/scholarsphere/wiki/Testing-Scripts#sanity-checks) to ensure everything is working properly. If anything doesn't work, execute a roll back via Capistrano. Notes TDB.

## Later on the day of deployment
[[Capistrano Deploy Notes]]

### Merge Release branch back into Development
1. checkout develop branch
`git checkout develop`

1. Update develop code from repo
`git pull origin develop`

1. Merge release branch
`git merge rel-1.x.0` --no-ff

1. Run tests
`rspec`

1. Push changes up to develop
`git push origin develop`

### Clean up
1. Delete local **and** remote rel-1.x.0 branches
1. Don't forget to make sure qa is running the branch you want it to be running, it may be running out of master or rel-1.x.0 because of the release schedule.