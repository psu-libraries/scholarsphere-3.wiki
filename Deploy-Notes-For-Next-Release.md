This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

## Steps Before CAP

### Prep for External Files migration
1. Ensure the expected environment variables are set in the `application.yml` file on the relevant server: 

   **Note:** Double check the expected values for the server you're migrating. The below values are from `dce-fedora.vmhost.psu.edu`
```
  REPOSITORY_FILESTORE: '/opt/heracles/binaries'
  REPOSITORY_FILESTORE_HOST: 'https://dce-fedora.vmhost.psu.edu/binaries'
  REPOSITORY_EXTERNAL_FILES: 'true'
```

2. (Optional) You can also set a location for the migration log and the migration error log by setting `REPOSITORY_MIGRATION_LOG` and `REPOSITORY_MIGRATION_ERROR_LOG`. If you do not set these explicitly, the application will use `Rails.root.join('log', "external_files_conversion_#{TIMESTAMP}` and `external_files_conversion_errors_#{TIMESTAMP}`



## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

## Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer
