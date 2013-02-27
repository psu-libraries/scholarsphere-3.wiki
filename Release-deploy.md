## Local dev:
* <code>git checkout release</code>
* <code>git pull github release</code>
* <code>rspec</code>
* <code>bundle exec cucumber</code>
* <code>git tag -a -m "Tagging release 1.0" v1.0</code>
* <code>git push github release</code>
* <code>git push github --tags</code>

## Deploy to environments
* login into test machine
* change to system user for scholarsphere
* move to root directory for repo
* <code>git pull origin release</code>
* <code>git fetch --tags</code>
* <code>run deploy script</code>
