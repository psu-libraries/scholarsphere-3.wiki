Log into one of the production boxes, change into the current deployment dir, and start up the rails console via `RAILS_ENV=production bundle exec rails console`, and then issue the following commands.

```ruby
addrs = User.pluck(:email).reject { |addr| addr.blank? || addr !~ /@/ }
puts addrs.join(', ')
```