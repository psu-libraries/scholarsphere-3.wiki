This should probably be a wee rake task, but:

```ruby
User.pluck(:email).reject { |address| address.blank? || /@/.match(address) }.join(', ')
```