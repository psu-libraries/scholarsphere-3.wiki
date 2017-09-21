# Testing the Home Page

## Test Script

* Navigate to the Home Page

  ### Not Logged In

  * I should not see edit buttons 
  * I should see Marketing text, Featured Works, Recent Additions, Featured Researcher

    #### Marketing Text
      
      * Text should be white with a teal background and contain information

    #### Featured Items

      * Should be a list of items in the repository
      * Be able to click on an item and go to show page

    #### Recent Items

      * should be a list of items most recently added to the repository
      * Be able to click on an item and go to show page

    #### Featured Researcher

      * should see text about a researcher
      * should be able to click on "view other featured..." and see a list of researchers

    #### Word Cloud (Removed in ScholarSphere 3.0)

      * Navigate to the halfway section of the page. You will notice the *"Explore"* section with the Tag Cloud.
    1. Checking List vs Cloud view
      * First click the button that says "List", you should see the Tag Cloud turn into a Tag List instead.
      * Click the same button that now says "Cloud" and the list should revert back to the original cloud view.

    1. Checking Tags
      * Click a random tag and you will be redirected to a results page. Here you will find any files containing that tag as a keyword. Go through some of the results to verify that only those containing the tag clicked are displaying.
      * Repeat this will multiple tags.

    1. Checking View Order
       Beneath the Tag Cloud there are 3 buttons. *Z-A*, *A-Z*, and *Rank*
      * Click *Z-A* and see that the list changes order to reverse alphabetical.
      * Click *A-Z* and see that the list changes order to alphabetical.
      * Click *Rank* and see that the list changes order to most to least popular.
        ** This can be seen by taking notice to the size of the text. The higher the ranking, the bigger the text.
        ** Repeat these steps in List view as well.

  ### Logged In As administrator

  * I should see Edit buttons

    #### Marketing Text
      
      * Text should be white with a teal background and contain information
      * should have edit button
      * clicking edit button should bring up editor
      * changing and saving text in editor should change text

    #### Featured Items

      * Should be a list of items in the repository
      * should be able to drag and drop item in the list to reposition

    #### Recent Items

      * should be a list of items most recently added to the repository
      * Be able to click on an item and go to show page

    #### Featured Researcher

      * should see text about a researcher
      * should be able to edit the researcher and change the text
      * should be able to create a new researcher
      * should be able to click on "view other featured..." and see the old researcher and the new researcher

## Known Issues

* https://github.com/psu-stewardship/scholarsphere/issues/228

## Last Tested

* 01/11/2016 - Adam Wead
* 01/12/2016 - Adam Wead (staging)
* 01/14/2016 - Adam Wead (production)
* 01/26/2016 - Nick Yingling
* 02/22/2016 - Adam Wead
* 04/07/2016 - Nick Yingling
* 05/19/2016 - Carolyn Cole
* 06/13/2016 - M.Tribone (staging)
* 08/04/2016 - Carolyn Cole (local machine sufia 7)
* 04/05/2017 - Carolyn Cole (ss-new-qa)
* 05/01/2017 - M.Tribone (ss-new-stage)
* 05/23/2017 - Carolyn Cole (ss-new-stage)
* 05/30/2017 - awead (ss-new-qa)
* 05/31/2017 - pke (ss-new-prod)
* 06/06/2017 - Justin Patterson (ss-new-prod)
* 08/22/2017 - Kieran Etienne (stage)