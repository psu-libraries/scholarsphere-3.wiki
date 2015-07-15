This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

Steps Before CAP

1. cap production rbenv:update_ruby_build BRANCH_NAME=master
1. cap production rbenv:install BRANCH_NAME=master
1. cap production passenger:install BRANCH_NAME=master
1. cap production passenger:update_config BRANCH_NAME=master
cap staging passenger:update_config

Steps After CAP

1. If CAP gives this error: https://gist.github.com/cam156/faeb0dea921d0cc1af49 then on ss1prod & ss2prod

   ```
      sudo su - deploy
      cd scholarsphere/current
      touch tmp/restart.txt
   ```
1. Update the index of any file in a collection pronto so we get the correct sizes in existing collections (takes about 35 minutes)

   ```
      time RAILS_ENV=production bundle exec rake scholarsphere:update_collection_generic_file_index
   ```
1. Upload a File and add it to a collection.  Make sure the collection size is the file size
1. Load https://scholarsphere.psu.edu/collections/r781wk48c  Make sure the Collection contains 178 files and is 118MB
1. Clean up created file and collection