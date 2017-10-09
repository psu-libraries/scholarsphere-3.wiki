## Adding a User
```
obj = ActiveFedora::Base.find(<id>)
obj.edit_users += [<new user>]
obj.save
```

## Removing a User
```
obj = ActiveFedora::Base.find(<id>)
obj.edit_users -= [<user>]
obj.save
```