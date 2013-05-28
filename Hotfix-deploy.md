Branching model for Hotfix based off: http://nvie.com/posts/a-successful-git-branching-model/

1. `git checkout -b SCM-NNN`

Make changes and test.

Merge changes back into master

1. `git checkout master`

1. `git merge SCM-NNN`

1. `git tag -a vN.x.y -m 'Hotfix for release vN.x.y'`

Include the bugfix in develop

1. `git checkout develop`

1. `git merge SCM-NNNN`

