### Create the Release Branch

#### Standard Releases

Once all commits have been pushed to develop, and Travis is green, create the release branch from develop:
```
git checkout develop
git pull origin develop
git checkout -b release-<version #> develop
git push origin -u release-<version #>
```

#### Hotfixes

Hotfix releases are the same, except you'll take the release branch from what's currently in master instead of develop.

```
git checkout master
git pull origin master
git checkout -b release-<version #> master
git push origin -u release-<version #>
```

### Deploy and Test!

Follow any specific instructions for deploying the release the staging server. Once it's successfully completed, you can proceed with cleanup and merge the release branch back into master.

### Merge Release Branch into Master, and Tag

Assuming you don't have the master branch locally, you'll need to get that branch from the repository, which we assume is 'origin' if that is not the case then substitute 'origin' with the name of your repository. If you aren't sure of your repository name you can run `git remote -v` inside a git repo to see the names of your remote repositories.

1. Get remote branches (without merging them)
`git fetch origin`
1. Checkout master branch for merging
`git checkout origin/master -b master`
1. Merge release branch into master
`git merge rel-<1.x.0>`
1. Run spec tests
`rspec`
1. Tag master branch with release 
`git tag -a -m "Tagging release 1.x.0" v1.x.0`
1. Push changes made to master to remote repository
`git push origin master`
1. Push tags to remote repository
`git push origin --tags`

### Deploy to production:
1. deploy branch to environment:
`cap production deploy BRANCH_NAME=master`

### Don't forget to deploy to demo, after production release.
1. deploy branch to demo:
`cap demo deploy BRANCH_NAME=master`

[[Capistrano Deploy Notes]]

### Merge Release branch back into Development
1. checkout develop branch
`git checkout develop`

1. Update develop code from repo
`git pull origin develop`

1. Merge release branch
`git merge rel-1.x.0`

1. Run tests
`rspec`

1. Push changes up to develop
`git push origin develop`

### Clean up
1. Delete local **and** remote rel-1.x.0 branches
1. Don't forget to make sure qa is running the branch you want it to be running, it may be running out of master or rel-1.x.0 because of the release schedule.