This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

NOTE: This for the Sufia 7 release

## Steps Before CAP

### As of Sufia 7

Add scholarsphere.yml file with ffmpeg path settings according to:

```
    # Map hostnames onto ffmpeg paths
    config.ffmpeg_path_map = {
      'scholarsphere.psu.edu' => '/dlt/scholarsphere/ffmpeg/ffmpeg-production',
      'scholarsphere-qa.dlt.psu.edu' => '/dlt/scholarsphere/ffmpeg/ffmpeg-qa',
      'scholarsphere-staging.dlt.psu.edu' => '/dlt/scholarsphere/ffmpeg/ffmpeg-staging',
      'scholarsphere-demo.dlt.psu.edu' => '/dlt/scholarsphere/ffmpeg/ffmpeg-demo'
    }
```

### Merge release branch into master and tag
```
git checkout master
git merge release-2.7.0
git tag -a v2.7.0 -m "Tagging release 2.7.0"
git push
git push --tags
```

## CAP

`bundle exec cap production deploy BRANCH_NAME=master`

## Steps After CAP

### Verify

### Cleanup
1. Merge release branch back into develop and delete release branch
1. Notify on Yammer