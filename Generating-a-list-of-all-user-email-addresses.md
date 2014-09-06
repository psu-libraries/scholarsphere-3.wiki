This should probably be a wee rake task, but:

```ruby
addrs = User.pluck(:email).reject { |addr| addr.blank? || addr !~ /@/ }
puts addrs.join(', ')
```