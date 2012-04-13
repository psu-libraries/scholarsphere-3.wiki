There will help you See The Light of the glory and beauty of Ruby.

* [Ruby style guide](https://github.com/styleguide/ruby) (naming & formatting conventions)

To set a variable based on the condition of a value in another variable, use this pattern:

```ruby
@var = other_var || "default value"
```
instead of this one:

```ruby
if other_var
  @var = other_var
else
  @bar = "default value"
end
```

and if the other value might be coming from a Hash, use this:

```ruby
@var = my_hash.fetch("other_var", "default value")
```

