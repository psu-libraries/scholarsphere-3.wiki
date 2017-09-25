This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP


## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

Verify that file_viwe_stats and work_view_stats still have their primary key and auto_increment
```
RAILS_ENV=production bundle exec rails db
> describe work_view_stats;
> describe file_view_stats;
```

Fix table(s) if needed (I really do not think we need this but to be certain this is documented I am putting the steps I took on QA here)
```
# needed if the other two steps fail due to conflict in ids
# SET @rank:=0;
# update work_view_stats set id=@rank:=@rank+1;
alter table work_view_stats add primary key(id);
ALTER TABLE work_view_stats MODIFY COLUMN id INT NOT NULL AUTO_INCREMENT;
```

Update Titles
```
 RAILS_ENV=production bundle exec rake scholarsphere:migrate_titles:dry_run
 RAILS_ENV=production bundle exec rake scholarsphere:migrate_titles:run
 RAILS_ENV=production bundle exec rake scholarsphere:migrate_titles:dry_run
```


Query Google for a report since the beginning of June (runs for more than an hour)
```
RAILS_ENV=production bundle exec rake scholarsphere:stats:user_stats['2017-06-01']
```


### Verify

### Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer


## Steps for Sufia 7.3 (keeping for later)
Load the workflows
```
RAILS_ENV=production bundle exec rake curation_concerns:workflow:load
```

Create the default admin set
```
RAILS_ENV=production bundle exec rake sufia:default_admin_set:create
```

Put all works into the default Admin Set
```
RAILS_ENV=production bundle exec rake sufia:migrate:move_all_works_to_admin_set
```
