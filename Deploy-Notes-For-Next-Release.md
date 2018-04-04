This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

### ReCaptcha

Verify the production `application.yml` has the correct ReCaptcha keys. See [configuration page](http://sites.psu.edu/dltdocs/?p=4084) for more information.

### Solr config

Verify `schema.xml` and `mapping.txt` in production matches master files under `solr/config`.

### Upload Limit

Ensure `application.yml` has a correct setting for `upload_limit`. See [configuration page](http://sites.psu.edu/dltdocs/?p=3521)

## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

### Solr Reindexing

Reindex aliases and file sets to enable searching on parts of filenames, and retrieving canonical names
from aliases.
```
RAILS_ENV=production bundle exec rails c
> Alias.all.map(&:update_index)
> FileSet.all.map(&:update_index)
```

### Verify

### Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer
