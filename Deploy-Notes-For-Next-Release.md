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

And service_instance and virtual_host names according to:
```
    config.hosts_vhosts_map = {
      'ss2test' => 'https://scholarsphere-test.dlt.psu.edu/',
      'ss1demo' => 'https://scholarsphere-demo.dlt.psu.edu/',
      'ss1qa' => 'https://scholarsphere-qa.dlt.psu.edu/',
      'ss2qa' => 'https://scholarsphere-qa.dlt.psu.edu/',
      'ssjobs1qa' => 'https://scholarsphere-qa.dlt.psu.edu/',
      'ss1stage' => 'https://scholarsphere-staging.dlt.psu.edu/',
      'ss2stage' => 'https://scholarsphere-staging.dlt.psu.edu/',
      'ssjobs1stage' => 'https://scholarsphere-staging.dlt.psu.edu/',
      'ss1prod' => 'https://scholarsphere.psu.edu/',
      'ss2prod' => 'https://scholarsphere.psu.edu/',
      'ssjobs1prod' => 'https://scholarsphere.psu.edu/'
    }
```

Map stats_email according to:
```
    def config.stats_email
      vhost = ScholarSphere::Application.get_vhost_by_host[0]
      if vhost == 'scholarsphere.psu.edu'
        'ScholarSphere Stats <umg-up.its.sas.scholarsphere-email@groups.ucs.psu.edu>'
      else
        "\"ScholarSphere Stats #{vhost}\" <umg-up.its.sas.scholarsphere-qa-email@groups.ucs.psu.edu>"
      end
    end
```

update secrets.yml file with google_analytics_id:
```
    # Map hostnames onto Google Analytics tracking IDs
    config.ga_host_map = {
      'scholarsphere-test.dlt.psu.edu' => 'UA-33252017-1',
      'scholarsphere.psu.edu' => 'UA-33252017-2',
      'scholarsphere-qa.dlt.psu.edu' => 'UA-33252017-3',
      'scholarsphere-demo.dlt.psu.edu' => 'UA-33252017-4',
      'scholarsphere-staging.dlt.psu.edu' => 'UA-33252017-5'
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