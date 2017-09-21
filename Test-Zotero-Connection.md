1. Prerequisites (Only done once)
   1. Create a zotero account
   1. Install Zotero on your computer
   
      You need zotero 5 or better for the publish capabilities
      1. download and install the latest 5.0 version from: [zotero](https://www.zotero.org/support/5.0)
      2. connect application with zotero account
         * edit preferences and choose the sync tab
         * enter you zotero information from the previous step and click link


1. Edit your User Profile on server
   1. Click login
   1. Under your name choose `Edit Profile`
   1. Clear your user account if already linked (you will not see a button to connect to zotero)
      on the server in the rails console (`bundle exec rails c production`)
      ```
      u = User.find_by(login:'cam156')
      u.arkivo_subscription = nil
      u.zotero_userid = nil
      u.save
      ``` 
   1. Need to go to the rails console to do this on the correct server
         ```
         sudo su - deploy
         cd scholarsphere/current
         bundle exec rails c production
         user = User.find_by( login: "<your login>")
         user.zotero_userid = nil
         user.arkivo_subscription = nil
         user.save
         ```

1. Click the link with Zotero

   *should forward you to a zotero screen where you should login (if needed) and click "Allow Access" which should forward you back to ScholarSphere
   * You should see a flash message that says `Successfully connected to Zotero!`

1. Verify that there were no errors on the Resque queue
   go to `/admin/queues/failed`  you should not see a failure.

1. Publish a paper with zotero

1. See that paper show up under My Works

Last Tested
-------------
05-31-2017 Carolyn Cole (ss-qa-new)
06-06-2017 Carolyn Cole (ss-prod-new)