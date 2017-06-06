* User should login

## The user should be able to create a empty collection

* User should go to their dashboard
* User should click the "Create Collection" button in the top left near upload
* User should fill in the title, description, and keyword
* Select "Create Empty Collection" button
* User should be redirected to the collection page

   * Collection should show title, description, and keyword
   * Should have zero bytes and zero total items

* Collection should should up on the my collections page
* Select "My Works" tab
* Select the check boxes next to some existing works in the works listing
* User should click on "Add to Collection"
* User should see their collection in the list with a radio button next to it
* User should select their collection radio button
* User should click "Add to Collection"
* User should be redirected to the collection and the collection should show their works


## The user should be able to create a populated collection by selecting works from my works page

* User should go to my works
* User should select works
* User should click "Add to Collection"
* User should click "Create New Collection"
* User should fill in  title
* User should fill in description
* User should fill in keyword
* User should click "create new collection"
* User should be redirected to the collection show page
* The collection should include the selected works

## The user should be able to remove a work from a collection by going to the collection edit page

* User should go to my collections page
* User should select edit collection in the action drop down for a collection
* User should choose Remove From Collection in the action menu for the work
* User should be redirected to the show page with the work removed

## The user should be able to edit collection metadata

* User should go to my collections page
* User should select "Edit Collection" in the action drop down of the collection
* User should be able to change the title, and description
* User should Click "update collection"
* User should be redirected back to collection show page

## The user should be able to delete a collection from the My Collections list

* User should go to my collections page
* User should select "Delete Collection" in the action drop down of the collection
  * Note which files are contained in the collection
* User should confirm deletion
* Make sure files in the collection no longer point to the collection

## Known Issues

* https://github.com/psu-stewardship/scholarsphere/issues/886
* https://github.com/psu-stewardship/scholarsphere/issues/665

## Last Tested

* 01/11/2016 - Adam Wead
* 01/12/2016 - Adam Wead (staging)
* 01/26/2016 - Nick Yingling
* 2/24/2016 - Carolyn Cole
* 04/07/2016 - Nick Yingling
* 05/23/2016 - Carolyn Cole
* 06/13/2016 - M.Tribone (staging)
* 08/09/2016 - Carolyn Cole (local sufia 7)
* 04/06/2016 - Carolyn Cole (ss-qa-new) Bytes failed the works do not have size
* 04/28/2016 - Carolyn Cole (ss-stage-new) 
* 05/01/2017 - M.Tribone (ss-stage-new)
* 05/26/2017 - Adam Wead (ss-stage-new)
* 05/31/2017 - Adam Wead (ss-qa-new)
* 06/06/2017 - Kieran Etienne (ss-prod-new)