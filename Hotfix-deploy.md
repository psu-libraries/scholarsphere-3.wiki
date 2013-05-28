Branching model for Hotfix based off: http://nvie.com/posts/a-successful-git-branching-model/

1. `git checkout -b hotfix-NNN`

Make changes and test.

Merge changes back into master

1. `git checkout master`

1. `git merge hotfix-NNN`

1. `git tag -a vN.x.y -m 'Hotfix for release vN.x.y'`

Next, include the bugfix in develop, too:
1. `git checkout develop`

1. `git merge hotfix-NNNN`

