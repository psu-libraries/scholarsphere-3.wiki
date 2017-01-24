## Caching Solr and Fedora

Downloading Solr and Fedora each time for testing can take time. Also, Apache will throw `Bandwidth Exceeded` errors, so we need to cache these downloads in order to not hit Apache all the time.

This happens in `.travis.yml`

``` yaml
cache:
  directories:
    - "dep_cache"
before_install:
  - "mkdir -p dep_cache"
  - "ls -l dep_cache"
  - "cp config/travis/solr_wrapper_test.yml config/solr_wrapper_test.yml"
  - "cp config/travis/fcrepo_wrapper_test.yml config/fcrepo_wrapper_test.yml"
```

We setup a directory on Travis called `dep_cache` and have special config files for solr_wrapper and fcrepo_wrapper that download their files to that directory. During the `before_install` of the Travis build, we ensure the directory is there (if it isn't already), list its contents to the log file, and copy over the Travis-specific config files.

The cache will already be present in the develop branch, and any new branches created *should* use the same cache. You can look at the log file for each build to verify the files are present.

### Clearing the Cache

If we update the versions of Solr or Fedora, the wrapper gems should simply download new files and place them in the existing cache folder. The old files will remain until explicitly removed by us or Travis.