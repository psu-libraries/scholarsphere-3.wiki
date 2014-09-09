Log into one of the production boxes, change into the current deployment dir, and start up the rails console via `RAILS_ENV=production bundle exec rails console`, and then issue the following commands.

```ruby
User.pluck(:email).reject { |addr| addr !~ /@/ || !User.find_by_email(addr).ldap_exist? }
```