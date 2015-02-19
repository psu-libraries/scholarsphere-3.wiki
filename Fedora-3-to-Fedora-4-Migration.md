Gather information about all the objects in the Fedora 3 repository:

    RAILS_ENV=production bundle exec rake premigrate:f3_audit["/path/to/fedora3.yml"]

You can see the information gathered by querying MySQL directly:

    mysql -umysql_user -pmysql_pwd -hmysql_host
    select * from migrate_audits;



