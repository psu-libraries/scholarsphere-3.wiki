## Batch File Upload (ScholarSphere 2.0 only)

Test uploading 4 images or different files:

* Login using the Log In button at the top right of the page
  * should be redirected to your dashboard
* Click ‘Upload’ at the top left of the page
  * should be on the ‘My Computer’ tab 
* Agree to the ScholarSphere’s Deposit Agreement
* Click ‘Select files…’ and navigate to the files to be uploaded
  * choose a few files of different formats (images, PDFs, word docs, binaries)
* ‘Start Upload’
  * you should see the files being uploaded and be redirected to 'Apply Metadata' screen
  * Check that the default license is Attribution-NonCommercial-NoDerivs 3.0 United States
  * Check that the creator is set to your name  (Last Name, First Name format)
* Fill in bulk descriptions
* Click on Show additional Fields
  * should see 9 additional fields
* Fill in new fields
  * check help tags
  * Subject, Language and Location should show auto completes
* Choose the privacy of the file you are uploading
  * private and Penn State files should not be visible when you are in an incognito window (not logged in)
  * you can give permissions to individuals and groups.
    * you should see a list of the UMGs you belong to in group selection
    * select a group, a permission, and click the plus sign
       * you should see the group added to the table of permissions
    * find a user, a permission and click the plus sign
       * you should see the user added to the table of permissions
       * you should be able to auto complete on user id or user name (first or last)
* Click Save
  * you should be redirected to the My File Listing
  * you should see your new files in your listing
  * you should also see your files in the recently uploaded   

## Work creation and upload *(ScholarSphere 3.0 only)*

Test uploading 4 images or different files:

* Login using the Log In button at the top right of the page
  * should be redirected to your dashboard
* Click ‘Create Work’ at the top left of the page
  * should be on the ‘Metadata’ tab 
* Fill in required descriptions (Title, Creator, Keywords, Rights, and Resource Type)
  * Check that the default license is Attribution-NonCommercial-NoDerivs 3.0 United States
  * Check that the creator is set to your name  (Last Name, First Name format)
* Click on Show additional Fields
  * should see 9 additional fields
  * Subject, Language and Location should show auto completes
* Click on the ‘Files’ tab
* Click ‘Add Files’ and navigate to the files to be uploaded
  * choose a few files of different formats (images, PDFs, word docs, binaries)
  * click the ‘Upload all local files’ button
  * you should see the files being uploaded
* Choose the privacy of the file you are uploading in the right hand widget
  * private and Penn State files should not be visible when you are in an incognito window (not logged in)
  * you can give permissions to individuals and groups.
    * you should see a list of the UMGs you belong to in group selection
    * select a group, a permission, and click the plus sign
       * you should see the group added to the table of permissions
    * find a user, a permission and click the plus sign
       * you should see the user added to the table of permissions
       * you should be able to auto complete on user id or user name (first or last)
* Agree to the ScholarSphere’s Deposit Agreement
* Click on Save ‘Save’ button
  * you should see the saving progress bar and be redirected to 'Work Show Page' screen
  * you should see the message "Uploading in progress" under Items
  * you should also see your work under "My Files" OR "Shared with Me" if uploaded on behalf of someone else 
  * you should also see your work in the recently uploaded on the home page  

## Testing Files

* Files show up in the ‘Recent Additions’ list
* Global search
  * However, only finds files if a full name is used. Does not search partial entries
* My Works search
  * However, only finds works if a full name is used. Does not search partial entries
* Using the check boxes, I was able to edit multiple works selected at the same time
  * Make changes to all fields and save after each one
  * Confirm all changes are made to works
  * Remove some of the changes and save after each one
  * Confirm all changes are made to works
* Using the check boxes, I was able to delete multiple works at the same time

* Check all options using ‘Action’ Drop Menu for each file uploaded
  * Edit Work
  * Delete Work
  * Highlight Work
  * Un-Highlight File
    * Works both in Profile Edit and in Drop Menu
  * Transfer Ownership
    * Cannot transfer ownership to myself

## Known Issues

* https://github.com/psu-stewardship/scholarsphere/issues/890

## Last Tested

* 01/11/2016 - Adam Wead
* 01/12/2016 - Adam Wead (staging)
* 01/14/2016 - Adam Wead (production)
* 01/26/2016 - Nick Yingling
* 02/23/2016 - Adam Wead
* 04/07/2016 - Nick Yingling
* 05/20/2016 - Carolyn Cole
* 06/13/2016 - M.Tribone (staging)
* 08/05/2016 - Carolyn Cole (local sufia 7)
* 04/05/2017 - Carolyn Cole (ss-qa-new)  Upload fails due to upload directory not being shared between servers
* 04/06/2017 - Carolyn Cole (ss-qa-new) Upload fails to fits.sh being missing
* 05/01/2017 - M.Tribone (ss-stage-new)
* 05/23/2017 - Carolyn Cole (ss-stage-new) 
* 05/30/2017 - Adam Wead (ss-qa-new)
* 05/31/2017 - pke (ss-prod-new)