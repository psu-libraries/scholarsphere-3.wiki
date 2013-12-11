## Local dev:
* <code>git checkout master</code>
* <code>git pull github master</code>
* <code>rspec</code>
* <code>bundle exec cucumber</code>
* <code>git tag -a -m "Tagging release 1.0" v1.0</code>
* <code>git push github master</code>
* <code>git push github --tags</code>

## Deploy to environments
`cap -s branch=[branchname] [environment] deploy`

[[Capistrano Deploy Notes]]



