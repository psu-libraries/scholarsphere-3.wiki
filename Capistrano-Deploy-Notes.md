Deploy command where environment is one of qa|staging|demo|production:
`cap [environment] deploy`

Other helpful deployment options
* deploy to staging environment: `cap staging deploy`
* deploy a specific branch, develop to qa environment: `cap -s branch=develop qa deploy`
* deploy a specific revision, in this case c9800f1, to staging environment: `cap -s revision=c9800f1 staging deploy`
* deploy a specific tag, my_tag, to production environment: `cap -s tag=my_tag production deploy`


***
## Update ruby version for rbenv through Capistrano
* Update the .ruby-version file

* update rbenv and ruby-build to know of newer versions
`cap [environment] rbenv:update` &
`cap [environment] rbenv:setup`

* Update deploy.rb
Modify the version number on this line `set :rbenv_ruby_version, "2.0.0-p353"`

* On local machine: update rbenv / ruby
`cd ~/.rbenv/plugins/ruby-build/`
`git pull`

* Ensure project .ruby-version points to new version then:
`gem install bundler`
`bundle install`

* Continue on with normal deployment.