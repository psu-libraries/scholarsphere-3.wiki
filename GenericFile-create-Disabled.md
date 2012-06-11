The create method on the GenericFile has been disabled by requiring terms_of_service to be present and valid before a GenericFile can be created.  This has been implemented to keep people from uploading data to the system without agreeing to the terms of service defined by the system.

GenericFile.create will result in a GenericFile with the pid __DO_NOT_USE__

To create a new GenericFile:
```
 f = GenericFile.new
 f.terms_of_service = '1'
 f.save
```
