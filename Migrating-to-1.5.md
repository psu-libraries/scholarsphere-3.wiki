# DEVELOPMENT

## Stop services

 * Stop Rails server
 * Shut down resque-pool: `kill -2 $(cat tmp/pids/resque-pool.pid)`
 * Shut down Solr and Fedora: `bundle exec rake jetty:stop`

## Ruby 2.0

 * Update RVM: `rvm get stable`
 * Reload RVM in your shell: `rvm reload`
 * Install Ruby 2.0: `rvm install 2.0.0`
 * Set Ruby 2.0 as default: `rvm use 2.0.0 --default`

## Hydra 6.0

 * Switch to development branch: `git checkout develop`
 * Pull latest from development branch: `git pull origin develop`
 * Use Ruby specified in .rvmrc: `source .rvmrc`
 * Revert changes to hydra-jetty: `(cd jetty; git checkout .)`
 * Update to latest hydra-jetty: `git submodule update`
 * Update dependencies: `bundle install`
     * If bundle complains, blow away your Gemfile.lock file and retry
 * Migrate database: `bundle exec rake db:migrate`
 * Update jetty config (incl. new Solr config and schema): `bundle exec rake jetty:config`
 * Start Fedora and Solr: `bundle exec rake jetty:start`
 * Start resque-pool: `bundle exec resque-pool --daemon --environment development start`
 * Make sure tests are passing: `bundle exec rake spec cucumber:ok`
 * Resolrize objects: `bundle exec rake scholarsphere:resolrize`
 * Regenerate sitemaps: `bundle exec rake sitemap:generate`
 * Start Rails server: `rails s`

# PRODUCTION

## RVM/Ruby

 * **(Update this when going through deployment on Weds, 4/10)**
 * Update RVM: `rvm get stable`
 * Install Ruby 2.0: `rvm install 2.0.0`

## Hydra 6.0

 * **(Update this when going through deployment on Weds, 4/10)**
 * **(Use existing `script/deploy_test.sh` where possible)**
 * Shut down servlet container: `bundle exec rake jetty:stop`
 * Shut down resque-pool: `kill -2 $(cat tmp/pids/resque-pool.pid)`
 * Pull latest from develop branch: `git pull origin develop`
 * Update to latest hydra-jetty: `git submodule update`
 * Update dependencies: `bundle install`
     * If bundle complains, blow away your Gemfile.lock file and retry
 * Update jetty config (incl. new Solr config and schema): `bundle exec rake jetty:config`
 * Restart servlet container: `bundle exec rake jetty:start`
 * Restart resque-pool: `bundle exec resque-pool --daemon --environment development start`
 * Migrate database: `bundle exec rake db:migrate`
 * Resolrize objects: `bundle exec rake scholarsphere:resolrize`
 * Regenerate sitemaps: `bundle exec rake sitemap:generate`
