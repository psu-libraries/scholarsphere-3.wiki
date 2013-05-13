Make sure you are in ScholarSphere directory
```
git checkout develop
git pull origin develop
git checkout -b release-<version #> develop
commit -am "Version <version #>"
git push origin release-<version #>
bundle install
rake jetty:start
rspec
cucumber
```