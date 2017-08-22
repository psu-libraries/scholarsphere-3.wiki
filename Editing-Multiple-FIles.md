**_This test assumes you have already uploaded a few files and are on the My File Listing_**

* Select 3 files using check-boxes next to the files
* Click 'Edit Selected' to edit all files
  * you should get redirected to "Batch Edit Descriptions" page
  * you should see the correct files list at the top of the page
* Test the Metadata Tab
  * Opened 'Creator' tab **(repeat for all sections)**
    * you should see a form with the existing Creators for the files filled in
      * this is a combined list, so if each file had a different creator you will see 3 creators in the list
  * change creator name
  * click save
    * you should see a spinning wheel while the changes are applied
    * you should then see  Changes applied to all 3 files
  * to test that you changes were applied search for the term you just added and make sure all you files are found
* Test the Collaborators Tab
  * Change to Penn State Visibility
    * go back to My Files
    * verify changes were applied to all 3 files
  * Open a new batch edit page with the same three files
    * add an additional user with View/Download permissions and click "Save"
    * reload the page using the the browser and verify the new user has access

## Know issues

  * [#803: Batch Edit: Adding additional user and group permissions is not working](https://github.com/psu-stewardship/scholarsphere/issues/803)

## Last Tested

* 01/11/2016 - Adam Wead
* 01/13/2016 - Adam Wead (staging)
* 01/27/2016 - Nick Yingling
* 02/26/2016 - Carolyn Cole
* 04/06/2016 - Nick Yingling
* 05/23/2016 - Carolyn Cole
* 06/10/2016 - M.Tribone (staging)
* 08/10/2016 - Carolyn Cole ( local sufia 7)
* 04/28/2017 - Adam Wead (3.0 staging)
* 05/25/2017 - M.Tribone (ss-stage-new)
* 05/31/2017 - Carolyn Cole (ss-qa-new)
* 06/06/2017 - M.Tribone (ss-libraries)
* 08/22/2017 - Kieran Etienne (stage)