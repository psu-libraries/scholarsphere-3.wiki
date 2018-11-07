This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

1. **Remove bad files in file sets** Do not forget to do this!!!
   ```
   sudo su - deploy
   cd scholarsphere/current
   bundle exce rails c production
   ids = ['pk0698872c', 'b2r36tz63h', '37p88cg59z', 'cc247ds72p', 'vx059c823n', 'm37720f595', '5qf85n964x', 'cfx719m84v', '4f4752g54p']
   ids.each {|id| fs = FileSet.find(id); fs.files.reject {|file| file.model_type.map(&:to_s).include?('http://pcdm.org/models#File') }.each(&:destroy)}
   ```

1. ~~List file sin binary store~~
   ```
   sudo su - deploy
   cd /scholarsphere/ssrepo1stage-new/fedora/SSstageFedora/binary.store/
   find -L -type f > ~/scholarsphere/current/files_in_binary_store.txt
   sed "s/^.\///g"  ~/scholarsphere/current/files_in_binary_store.txt > ~/scholarsphere/current/files_in_binary_store2.txt
   sort -u ~/scholarsphere/current/files_in_binary_store2.txt > ~/scholarsphere/current/sorted_files_in_binary_store.txt
   vi ~/scholarsphere/current/sorted_files_in_binary_store.txt # remove all lines after and including solr
   ``` 

1.  ~~List files referenced by objects~~
   ```
   sudo su deploy
   bundle exec rails c production
     run code here: https://gist.github.com/cam156/6c70e40ff1b8e445a2312aae852d2c9b
   sort -u files_in_repo_take2.txt > sorted_files_in_repo.txt
   ```

1. ~~Difference the files~~
   ```
   sudo su deploy
   diff sorted_files_in_binary_store.txt sorted_files_in_repo.txt > diff.txt
   sort -V diff.txt > sorted_diff.txt
   vi sorted_missing_files.txt # remove lines before >
   sed "s/^> //g"  ~/scholarsphere/current/sorted_diff.txt > files_for_rm.txt
   ```

1. ~~Remove the files (as you!!!)~~
   ```
   cd /scholarsphere/ssrepo1stage-new/fedora/SSstageFedora/binary.store/
   sudo xargs rm  < ~deploy/scholarsphere/current/files_for_rm.txt
   ```

1. ~~Set the system in read only mode https://github.com/psu-stewardship/scholarsphere/wiki/Read-Only-Mode~~

## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

### Migration

### Prep for External Files migration
1. Kill resolrize

   1. Find pid on resque
   1. kill it on the ss-jobs-qa

1. Update embargo that should be deactivated

  ```
   RAILS_ENV=production bundle exec rails c
     date = Date.parse("2018-06-16T00:00:00Z")
     service = ExpirationService.new(date)
     service.run
  ```

1. Ensure the expected environment variables are set in the `application.yml` file on the relevant server: 

   **Note:** Double check the expected values for the server you're migrating. The below values are from `dce- 
 fedora.vmhost.psu.edu`
  ```
    REPOSITORY_FILESTORE: '/opt/heracles/binaries'
    REPOSITORY_FILESTORE_HOST: 'https://dce-fedora.vmhost.psu.edu/binaries'
    REPOSITORY_EXTERNAL_FILES: 'true'
  ```

1. (Optional) You can also set a location for the migration log and the migration error log by setting `REPOSITORY_MIGRATION_LOG` and `REPOSITORY_MIGRATION_ERROR_LOG`. If you do not set these explicitly, the application will use `Rails.root.join('log', "external_files_conversion_#{TIMESTAMP}` and `external_files_conversion_errors_#{TIMESTAMP}`

1. Run one of the files through
   ```
   RAILS_ENV=production bundle exec rails c
       ExternalFilesConversion.new(GenericWork).convert(id: "6hd76rz936")
   ```

1. Ensure that file migrated properly
   1. look in the binary directory to make sure the file exists
   1. Got to the uri in ScholarSphere
   1. Download the file individually
   1. Download the work as a zip 

1. Run the rest of the migration (may need to run them individually)
   ```
    time RAILS_ENV=production bundle exec rake scholarsphere:external_files:internal_to_external_files
   ```
  Did the migration fail mid run??  If so you can check the log for the last run object
   ```
   cd tmp/external_files_conversion/<date stamp>
   grep <last id> *
   cp <file from above>.txt <file from above>_remianing.txt
   vi <file from above>_remianing.txt
      :/<last id>
      (note the line number)
      :dd (line number -1)
      :wq
   cat <file from above>_remianing.txt <files after above> >> remaining.txt 
   RAILS_ENV=production bundle exec rake scholarsphere:external_files:convert_pid_file[tmp/external_files_conversion/<date stamp>/remaining.txt] 
   ```

1. Test migration
   ```
   ```

1. Evaluate errors
   ```
     RAILS_ENV=production bundle exec rails c
     ExternalFilesConversion.new(GenericWork).convert(file: "/path/to/pidfile.txt")
   ```

Done!

## Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer
