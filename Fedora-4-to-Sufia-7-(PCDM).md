# Data migration plan
1. Collection Becomes Collection
  1. Make sure Encoding in metadata works during the migration 
1. GenericFile Becomes GenericWork & FileSet
  1. GenericWork.id = GenericFile.id
  1. Versions: Hector's code handles this, but the order may be invalid project_hydra/sufia/import_s6
     * make sure to keep the update and created dates
     * import_current_version in import_s6 branch should use actor stack
  1. Permissions: Hector's code handles this, but the order may be invalid project_hydra/sufia/import_s6
  1. Thumbnails - We are thinking we are throwing away thumbnails and allowing Sufia 7 to regenerate thumbnails
  1. Make sure Encoding in metadata works during the migration 
  1. Migrate related URLs if they point back into ScholarSphere - do we even need this?
1. Batch Becomes hasRelatedWork predicate on GenericWork (Need project_hydra/sufia/#1711)
1. Activity - In Redis.  Need to migrate from Work ID to new File Set ID
1. Audit logs - In MySQL. Need to migrate from Work ID to new File Set ID
1. Featured Works - In MYSQL. Database Migration
1. Analytics - In MySQL.  Account for views of a work & views and downloads of a file set
   1. May need to start with views of the work/fileset being a copy of the GenericFile views/downloads

# Code change
1. Keep existing URLs valid - Alias /files to concern/generic_works
1. Resource type is not a base term
1. Shared File directory between web application machines is needed for thumbnails


Below are the steps to audit the Fedora 4 to Sufia 7 (PCDM) migration. The basic workflow is as follows:

1. Gather the list of all objects( Collections, GenericFiles, & map Batches) in the Fedora 4 repo and store them in a MySQL table. 
2. Migrate the data.
3. Loop through all the Fedora 4 objects in the MySQL table and make sure that (a) they exist in the Fedora 4 repo and (b) their model (Collection = Collection, GenericFile = GenericWork (with related works) & FileSet) matches with their mapped model set.

You can perform steps 1 and 2 in whatever order. The only requirement to perform step 1 is that you have access (i.e. the URL) to a running Fedora 4 repo with the original data. 

## left over need actual commands
Steps 1 and 3 are accomplished via `rake tasks` **available in the code base that supports Fedora 4**. 

STEP 1
------
To gather information about all the objects in the Fedora 3 repository run the following rake task:

    RAILS_ENV=production bundle exec rake premigrate:f3_audit["/path/to/fedora3.yml"]

Once this rake task completes, you can see the information gathered about the Fedora 3 objects by querying MySQL directly:

    mysql -umysql_user -pmysql_pwd -hmysql_host
    select * from migrate_audits;

STEP 2
------
To migrate the data, first clear out any existing Fedora 4 data:

    bundle exec rake fedora:migrate:reset RAILS_ENV=production

This may fail, in which case you can delete the data directly off of your Fedora server

    ssh ssrepo2qa
    cd /opt/heracles/fedora/data
    rm -Rf *
    service tomcat restart

Verify Fedora has restarted by listing the current directory and you should see

    fcrepo.activemq.dir  fcrepo.ispn.repo.CacheDirPath

Go ahead and re-run:

    bundle exec rake fedora:migrate:reset RAILS_ENV=production

Then, run the migration rake task:

    nohup time bundle exec rake scholarsphere:migrate:repository RAILS_ENV=production &

This executes in in the background and ignores hangup signals. You'll want to logout as the migration
will take several hours. When it's finished, you'll have a `report.json` file with the results and
`nohup.out` will tell you how long it took.

STEP 3
------
After the Fedora 3 data has been migrated to a Fedora 4 repository, run the following rake task:

    RAILS_ENV=production bundle exec rake aftermigrate:f4_audit

This task will make sure every Fedora 3 object listed in the MySQL table exists in the Fedora 4 repo and that the model for the object in Fedora 4 matches the model that the object had in Fedora 3. This task will update the MySQL table with the status of the audit for each object. To get a list of objects that failed the audit issue the following query: 

    mysql -umysql_user -pmysql_pwd -hmysql_host
    select * from migrate_audits where status != "OK";
