This page should be used to document the steps beyond `cap production deploy BRANCH_NAME=master` for the next release

NOTE: Any steps that should be repeated for each release should be integrated into our Capistrano tasks. This page is for one time steps for the next deployment.

Steps Before CAP

1. Be sure to drink your Ovaltine
1. cap production passenger:install BRANCH_NAME=master

Steps After CAP

1. If CAP gives this error: https://gist.github.com/cam156/faeb0dea921d0cc1af49 then on ss1prod & ss2prod

   ```
      sudo su - deploy
      cd scholarsphere/current
      echo x > tmp/restart.txt
   ```
1. We also had to run this step because we installed a new version of Passenger.

   ```
      cap production passenger:update_config BRANCHNAME=master
   ```
1. Make sure the big orange masthead is *not displayed* when visiting ScholarSphere as a non-authenticated user.
1. This link should redirect the user to the proper document (rather than throwing a system error): https://scholarsphere.psu.edu/files/scholarsphere:2801pg45f
