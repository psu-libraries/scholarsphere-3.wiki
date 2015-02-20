Below are the steps to audit the Fedora 3 to Fedora 4 migration. The basic workflow is as follows:

1. Gather the list of all objects in the Fedora 3 repo and store them in a MySQL table. 
2. Migrate the data.
3. Loop through all the Fedora 3 objects in the MySQL table and make sure that (a) they exist in the Fedora 4 repo and (b) their model (Batch, Collection, GenericFile) matches with their model in the Fedora 3 repo.

You can perform steps 1 and 2 in whatever order. The only requirement to perform step 1 is that you have access (i.e. the URL) to a running Fedora 3 repo with the original data. 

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
To migrate the data 
    [TODO: document this step]

STEP 3
------
After the Fedora 3 data has been migrated to a Fedora 4 repository, run the following rake task:

    RAILS_ENV=production bundle exec rake aftermigrate:f4_audit

This task will make sure every Fedora 3 object listed in the MySQL table exists in the Fedora 4 repo and that the model for the object in Fedora 4 matches the model that the object had in Fedora 3. This task will update the MySQL table with the status of the audit for each object. To get a list of objects that failed the audit issue the following query: 

    mysql -umysql_user -pmysql_pwd -hmysql_host
    select * from migrate_audits where status != "OK";
