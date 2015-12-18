Assuming you have a list of files that you need to replace the content on in an array called ids, the following code will open a file called <original_name>-redacted and replace the current content with the new content.

The code additionally marks the file as open access, assuming we have marked it as private when the issue was originally found.

```
error = []
ids.each do |id|
  gf = GenericFile.find(id)
  names = gf.filename[0].split(".")
  file = nil
  file = File.open("redacted/#{names[0]}-redacted.#{names[1]}")
  if ( file)
  content = file.read
  gf.content.content = content
  gf.create_derivatives
  gf.visibility = "open" 
  gf.save
  else
    error << id
    end
end
```

BE CAREFUL: Although you can delete a version of a file in Fedora by issuing a `curl -X DELETE` as shown below, be careful that this causes problems in ScholarSphere as documented in this ticket: https://github.com/projecthydra/active_fedora/issues/935

Additionally you may want to restore a version of the file by deleting the last version of the file and completely removing the current version.  

```
# todo Why were we doing this?
# rails c
#> gf = GenericFile.find("5712mp46w")
#> gf.content.versions.all
#> gf.content.restore_version "version1"
#> gf.save
#> exit
curl -X DELETE <version url> -u <user>:<password>
rails c
> gf.create_derivatives
> gf.save
```

Here is a way to deleting a version and side-stepping bug https://github.com/projecthydra/active_fedora/issues/935

```
id = "123456789"
gf = GenericFile.find(id)

# Find the version to delete. In this example, delete the first version:
version_uri_to_delete = gf.content.versions.first.uri
ActiveFedora.fedora.connection.delete(version_uri_to_delete)

# Add a dummy "version0" to make sure the count of versions
# does not change.
dummy_version = "version0"
versions_uri = version_uri_to_delete[0..version_uri_to_delete.rindex("/")-1]
ActiveFedora.fedora.connection.post(versions_uri, nil, {slug: dummy_version})
```
