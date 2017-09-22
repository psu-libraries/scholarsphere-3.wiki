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

Query Google for a report since the beginning of June
```
RAILS_ENV=production bundle exec rake scholarsphere:stats:user_stats['2017-06-01']
```

Update Titles
```
 RAILS_ENV=production bundle exec rake scholarsphere:migrate_titles:dry_run
 RAILS_ENV=production bundle exec rake scholarsphere:migrate_titles:run
 RAILS_ENV=production bundle exec rake scholarsphere:migrate_titles:dry_run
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
