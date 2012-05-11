1. (OPTIONAL) If you care about the data in your DB, dump it: `rake db:data:dump`
1. Install MYSQL
  * sudo apt-get install mysql-server (on ubuntu)
1. Edit `config/database.yml` to point at MySQL instead of SQLite
  * example database.yml with MySQL configs(https://github.com/psu-stewardship/scholarsphere/blob/master/config/database.yml.sample)
  * update the mysql path (/run/mysqld/mysqld.sock on ubuntu)
1. Create a user account for the app in MySQL
  * CREATE USER 'user'@'localhost' IDENTIFIED BY 'pass'; 
    * (note this account will only work on your local machine)
1. Grant this account privileges to app_development, app_test, and app_production
  * GRANT ALL PRIVILEGES ON app_development.* TO 'user'@'localhost'
  * GRANT ALL PRIVILEGES ON app_test.* TO 'user'@'localhost'
  * GRANT ALL PRIVILEGES ON app_production.* TO 'user'@'localhost'
1. Create the database: `rake db:create`, then `RAILS_ENV=test rake db:create`
  * If you get MySQL errors around here, it could be you need to refresh the MySQL gem within bundler as you may have already built it w/ native extensions on an earlier version of MySQL.  If that's the case, try `gem uninstall mysql` followed by `bundle install`
1. Migrate the database: `rake db:migrate`, then `RAILS_ENV=test rake db:migrate`
1. (OPTIONAL) Load the data you dumped earlier: `rake db:data:load`
1. (OPTIONAL) If you run 'rake:db:data:load' you must run `git checkout db/data.yml`