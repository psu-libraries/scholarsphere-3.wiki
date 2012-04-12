1. (OPTIONAL) If you care about the data in your DB, dump it: `rake db:data:dump`
1. Edit `config/database.yml` to point at MySQL instead of SQLite
[example database.yml with MySQL configs](https://github.com/psu-stewardship/scholarsphere/blob/master/config/database.yml.sample)
1. Create a user account for the app in MySQL
1. Grant this account privileges to app_development, app_test, and app_production
1. Create the database: `rake db:create`, then `RAILS_ENV=test rake db:create`
1. Migrate the database: `rake db:migrate`, then `RAILS_ENV=test rake db:migrate`
1. (OPTIONAL) Load the data you dumped earlier: `rake db:data:load`
1. (OPTIONAL) If you run 'rake:db:data:load' you must run `git checkout db/data.yml`


