## RVM/Ruby

 * Update RVM: `rvm get stable`
 * Install Ruby 2.0: `rvm install 2.0.0`

## Hydra 6.0

 * Pull latest from develop branch: `git pull origin develop`
 * Update dependencies: `bundle install`
     * If bundle complains, blow away your Gemfile.lock file and retry
 * Shut down servlet container: `bundle exec rake jetty:stop`
 * Update jetty config (incl. new Solr config and schema): `bundle exec rake jetty:config`
 * Restart servlet container: `bundle exec rake jetty:start`
 * Resolrize objects: `bundle exec rake resolrize`
 * Regenerate sitemaps: `bundle exec rake sitemap`
